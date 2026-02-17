# OpenClaw HomePod Voice Integration Guide

Integrate OpenClaw with Apple HomePod for voice announcements and presence detection.

## Overview

This guide covers:
- 📢 Voice announcements on HomePod
- 🏠 Presence detection (iPhone on network)
- 🗓️ Calendar reminder announcements
- 📱 iPhone Shortcut for voice input

## Prerequisites

- OpenClaw running on a local machine (Linux/macOS)
- HomePod on the same network
- Python 3.8+
- Node.js 18+

## Installation

### 1. Install Dependencies

```bash
# TTS engine (Microsoft Edge TTS)
pip3 install edge-tts --user

# Apple TV/HomePod control
pip3 install pyatv --user
```

### 2. Find Your HomePod

```bash
atvremote scan
```

Look for your HomePod in the output. Note the **Identifier** (MAC address format: `XX:XX:XX:XX:XX:XX`).

### 3. Create Voice Router Directory

```bash
sudo mkdir -p /opt/openclaw-voice-router
sudo chown $USER:$USER /opt/openclaw-voice-router
cd /opt/openclaw-voice-router
```

### 4. Create Configuration

Create `config.json`:

```json
{
  "reply_target": "phone",
  "homepod_id": "YOUR_HOMEPOD_ID",
  "homepod_voice": "en-US-AriaNeural",
  "homepod_volume": 45,
  "agent_id": "main",
  "openclaw_url": "http://localhost:18789",
  "port": 18800,
  "shortcut_token": "GENERATE_SECURE_TOKEN"
}
```

**Available voices:**
- English: `en-US-AriaNeural`, `en-US-GuyNeural`
- Ukrainian: `uk-UA-OstapNeural`, `uk-UA-PolinaNeural`
- German: `de-DE-ConradNeural`
- [Full list](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support)

Generate a secure token:
```bash
openssl rand -hex 16
```

### 5. Create HomePod Announce Script

Create `homepod_announce.sh`:

```bash
#!/bin/bash
set -e

export PATH="$HOME/.local/bin:$PATH"

HOMEPOD_ID="${HOMEPOD_ID:-}"
VOICE="${HOMEPOD_VOICE:-en-US-AriaNeural}"
TEXT="${ANNOUNCE_TEXT:-}"

if [ -z "$HOMEPOD_ID" ] || [ -z "$TEXT" ]; then
    echo "Error: HOMEPOD_ID and ANNOUNCE_TEXT required" >&2
    exit 1
fi

TMP_DIR="/tmp/openclaw-voice"
mkdir -p "$TMP_DIR"
AUDIO_FILE="$TMP_DIR/announce_$(date +%s).mp3"

# Generate TTS
edge-tts --voice "$VOICE" --text "$TEXT" --write-media "$AUDIO_FILE"

# Stream to HomePod
atvremote --id "$HOMEPOD_ID" stream_file="$AUDIO_FILE"

# Cleanup
rm -f "$AUDIO_FILE"
```

Make executable:
```bash
chmod +x homepod_announce.sh
```

### 6. Test Announcement

```bash
export HOMEPOD_ID="XX:XX:XX:XX:XX:XX"
export HOMEPOD_VOICE="en-US-AriaNeural"
export ANNOUNCE_TEXT="Hello from OpenClaw!"

./homepod_announce.sh
```

## Voice Router HTTP Service

### Create `server.js`

```javascript
const http = require('http');
const fs = require('fs');
const path = require('path');
const { spawn } = require('child_process');

const CONFIG_PATH = path.join(__dirname, 'config.json');
const config = JSON.parse(fs.readFileSync(CONFIG_PATH, 'utf8'));

function announceOnHomePod(text) {
  return new Promise((resolve, reject) => {
    const env = {
      ...process.env,
      HOMEPOD_ID: config.homepod_id,
      HOMEPOD_VOICE: config.homepod_voice,
      ANNOUNCE_TEXT: text
    };
    
    const proc = spawn('bash', ['homepod_announce.sh'], { cwd: __dirname, env });
    proc.on('close', code => code === 0 ? resolve() : reject(new Error(`Exit ${code}`)));
    proc.on('error', reject);
  });
}

const server = http.createServer(async (req, res) => {
  res.setHeader('Content-Type', 'application/json');
  
  if (req.method === 'POST' && req.url === '/api/announce') {
    const token = req.headers['x-shortcut-token'];
    if (token !== config.shortcut_token) {
      res.writeHead(401);
      return res.end(JSON.stringify({ error: 'Unauthorized' }));
    }
    
    let body = '';
    req.on('data', chunk => body += chunk);
    req.on('end', async () => {
      try {
        const { text } = JSON.parse(body);
        await announceOnHomePod(text);
        res.end(JSON.stringify({ ok: true }));
      } catch (e) {
        res.writeHead(500);
        res.end(JSON.stringify({ error: e.message }));
      }
    });
    return;
  }
  
  res.writeHead(404);
  res.end(JSON.stringify({ error: 'Not found' }));
});

server.listen(config.port, () => {
  console.log(`Voice Router on port ${config.port}`);
});
```

### Systemd Service

Create `/etc/systemd/system/openclaw-voice-router.service`:

```ini
[Unit]
Description=OpenClaw Voice Router
After=network.target

[Service]
Type=simple
User=YOUR_USERNAME
WorkingDirectory=/opt/openclaw-voice-router
ExecStart=/usr/bin/node server.js
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable openclaw-voice-router
sudo systemctl start openclaw-voice-router
```

## Presence Detection

### Create `presence.sh`

```bash
#!/bin/bash
# Detect if a device (e.g., iPhone) is on the network

DEVICE_IP="${DEVICE_IP:-192.168.1.100}"  # Your phone's static IP

if ping -c 1 -W 2 "$DEVICE_IP" &>/dev/null; then
    echo '{"home": true}'
else
    echo '{"home": false}'
fi
```

### Auto-Greeting on Arrival

Create `presence-monitor.sh`:

```bash
#!/bin/bash
export PATH="$HOME/.local/bin:$PATH"

DEVICE_IP="YOUR_PHONE_IP"
STATE_FILE="/tmp/presence_state"
CHECK_INTERVAL=60

[ -f "$STATE_FILE" ] || echo "unknown" > "$STATE_FILE"

while true; do
    PREV=$(cat "$STATE_FILE")
    CURR=$(ping -c 1 -W 2 "$DEVICE_IP" &>/dev/null && echo "home" || echo "away")
    
    if [ "$PREV" = "away" ] && [ "$CURR" = "home" ]; then
        export HOMEPOD_ID="XX:XX:XX:XX:XX:XX"
        export HOMEPOD_VOICE="en-US-AriaNeural"
        export ANNOUNCE_TEXT="Welcome home!"
        /opt/openclaw-voice-router/homepod_announce.sh
    fi
    
    echo "$CURR" > "$STATE_FILE"
    sleep $CHECK_INTERVAL
done
```

## Calendar Reminders

If using `gog` CLI for Google Calendar:

```bash
#!/bin/bash
# Announce upcoming calendar events

export GOG_ACCOUNT="your@gmail.com"
export PATH="$HOME/.local/bin:$PATH"

FROM=$(date -Iseconds)
TO=$(date -Iseconds -d "+15 minutes")

gog calendar events primary --from "$FROM" --to "$TO" --json | \
jq -r '.[] | select(.start.dateTime) | .summary' | \
while read summary; do
    export HOMEPOD_ID="XX:XX:XX:XX:XX:XX"
    export HOMEPOD_VOICE="en-US-AriaNeural"
    export ANNOUNCE_TEXT="Reminder: $summary"
    /opt/openclaw-voice-router/homepod_announce.sh
done
```

Add to crontab:
```bash
*/5 * * * * /opt/openclaw-voice-router/calendar-reminder.sh
```

## iPhone Shortcut (Voice Input)

Create a Shortcut with these steps:

1. **Dictate Text** (your language)
2. **Get Contents of URL**
   - URL: `http://YOUR_SERVER:18800/api/voice/request`
   - Method: POST
   - Headers:
     - `Content-Type: application/json`
     - `X-Shortcut-Token: YOUR_TOKEN`
   - Body JSON: `{"text": [Dictated Text]}`
3. **Get Dictionary Value** → `answer_text`
4. **Speak Text** (answer_text)

## OpenClaw AGENTS.md Integration

Add to your workspace `AGENTS.md`:

```markdown
## HomePod Announcements
- For important announcements, check presence first
- Script: `/opt/openclaw-voice-router/presence.sh`
- Announce: `/opt/openclaw-voice-router/homepod_announce.sh`
- Only announce during reasonable hours (8:00-23:00)
```

## Troubleshooting

### HomePod not found
```bash
atvremote scan
```
Ensure HomePod is on the same network/VLAN.

### TTS fails
```bash
edge-tts --list-voices | grep en
edge-tts --voice en-US-AriaNeural --text "Test" --write-media test.mp3
```

### Stream fails
```bash
atvremote --id XX:XX:XX:XX:XX:XX stream_file=test.mp3
```

### Permission denied
Check file permissions and that scripts are executable.

## Security Notes

- Keep `shortcut_token` secret
- Use HTTPS if exposing beyond LAN
- Consider firewall rules for the voice router port

## License

MIT - Use freely with OpenClaw!

---

*Created by the OpenClaw community*
