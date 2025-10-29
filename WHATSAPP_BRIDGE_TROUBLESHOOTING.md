# WhatsApp Bridge Troubleshooting Guide

## Common Issues and Solutions

This guide addresses common issues when running the WhatsApp MCP bridge and provides solutions to get your system working.

## Issue 1: WebSocket Connection Error

### Error Message
```
Error reading from websocket: websocket: close 1006 (abnormal closure): unexpected EOF
Client outdated (405) connect failure (client version: 2.3000.1021018791)
```

### Root Cause
This error occurs when:
1. WhatsApp Web API protocol has been updated
2. The `whatsmeow` library is outdated
3. WhatsApp is blocking unofficial clients
4. Your client version is no longer supported

### Solutions

#### Solution 1: Update whatsmeow Library

```bash
cd backend/whatsapp-mcp/whatsapp-bridge
go get -u github.com/tulir/whatsmeow@latest
go mod tidy
go run main.go
```

**When to use**: If you haven't updated the library in a while

**Success indicators**:
- New QR code appears
- Connection establishes without 405 error
- Messages start syncing

#### Solution 2: Clear Session Data

```bash
cd backend/whatsapp-mcp/whatsapp-bridge
rm -rf store/*.db
go run main.go
```

**When to use**: If session is corrupted or authentication fails

**Warning**: You'll need to scan QR code again to re-authenticate

**Success indicators**:
- Fresh QR code appears
- No session errors
- Authentication successful

#### Solution 3: Clone Fresh Repository

```bash
# Backup your current setup
cp -r backend/whatsapp-mcp backend/whatsapp-mcp-backup

# Clone fresh version
cd backend
rm -rf whatsapp-mcp
git clone https://github.com/lharries/whatsapp-mcp.git
cd whatsapp-mcp/whatsapp-bridge
go mod download
go run main.go
```

**When to use**: If updates don't work and you suspect codebase issues

**Success indicators**:
- Clean installation
- Latest library versions
- No compilation errors

#### Solution 4: Use System in Simulation Mode

If the bridge continues to fail, the system gracefully falls back to simulation mode:

**Features in Simulation Mode**:
- ✅ All UI functionality works
- ✅ Messages are "sent" and logged
- ✅ Retry logic functions correctly
- ✅ Admin dashboard shows statistics
- ✅ Message history is maintained
- ❌ No actual WhatsApp messages sent

**How to verify simulation mode**:
1. Check backend logs for: `WhatsApp bridge not available: Cannot connect to bridge`
2. Dashboard shows WhatsApp status as "Disconnected" (orange)
3. Message logs show `[SIMULATED]` prefix

**Advantages**:
- Develop and test without WhatsApp account
- No authentication hassles
- Unlimited testing without message limits
- Safe for development environment

## Issue 2: QR Code Not Appearing

### Error Message
```
REST server is running. Press Ctrl+C to disconnect and exit.
[No QR code displayed]
```

### Root Cause
1. Terminal doesn't support QR code rendering
2. Session already exists
3. Go application crashed before showing QR

### Solutions

#### Check if Already Authenticated
```bash
cd backend/whatsapp-mcp/whatsapp-bridge
ls -la store/
```

If you see `whatsapp.db`, you're already authenticated:
```
-rw-r--r--  1 user  staff  20480 Jan 15 10:30 whatsapp.db
```

**Solution**: Bridge should connect automatically, no QR needed

#### Force New QR Code
```bash
rm -rf store/whatsapp.db
go run main.go
```

#### Use Alternative QR Display
If your terminal doesn't support QR codes:

1. Modify the bridge to save QR as image
2. Use a QR code web viewer
3. Switch to a terminal that supports Unicode (iTerm2, Windows Terminal)

## Issue 3: Messages Not Syncing

### Symptoms
- Bridge connected successfully
- QR code scanned
- But messages don't appear in database

### Solutions

#### Wait for Initial Sync
First-time sync can take 5-30 minutes depending on:
- Number of chats
- Message history size
- Network speed

**Check sync progress**:
```bash
# In another terminal
sqlite3 backend/whatsapp-mcp/whatsapp-bridge/store/messages.db "SELECT COUNT(*) FROM messages;"
```

Run this every few minutes to see messages loading.

#### Verify Database Connections
```bash
cd backend/whatsapp-mcp/whatsapp-bridge
ls -la store/
```

Should see both files:
```
whatsapp.db    # Authentication data
messages.db    # Message history
```

#### Check Bridge Logs
```bash
# Look for sync-related logs
grep -i "sync" logs.txt
grep -i "message" logs.txt
```

**Healthy logs should show**:
- "Syncing conversations"
- "Loaded X messages"
- "Sync complete"

## Issue 4: Bridge Crashes on Startup

### Error Message
```
panic: runtime error: invalid memory address or nil pointer dereference
```

### Solutions

#### Missing Dependencies
```bash
cd backend/whatsapp-mcp/whatsapp-bridge
go mod download
go build
./whatsapp-bridge
```

#### Port Already in Use
If port 8080 is occupied:

Edit `main.go`:
```go
// Change from
http.ListenAndServe(":8080", router)

// To
http.ListenAndServe(":8081", router)
```

Update frontend to use new port:
```typescript
// In whatsapp_utils.py
WHATSAPP_BRIDGE_API = "http://localhost:8081/api"
```

#### SQLite Issues on Windows

**Error**: `CGO_ENABLED=0, go-sqlite3 requires cgo`

**Solution**:
```bash
# Install MSYS2 with MinGW
# Add to PATH: C:\msys64\ucrt64\bin

# Enable CGO
go env -w CGO_ENABLED=1

# Run bridge
go run main.go
```

## Issue 5: Rate Limiting / Temporary Ban

### Symptoms
- Bridge works for a while
- Then stops sending messages
- Logs show "rate limited" or "blocked"

### Root Cause
WhatsApp detects automated behavior and temporarily bans the account

### Solutions

#### Reduce Message Frequency
In `scheduler.py`, increase interval:
```python
# Change from
scheduler.add_job(
    func=process_scheduled_messages,
    trigger=IntervalTrigger(minutes=1),  # Current
    ...
)

# To
scheduler.add_job(
    func=process_scheduled_messages,
    trigger=IntervalTrigger(minutes=5),  # More conservative
    ...
)
```

#### Add Delays Between Messages
```python
# In scheduler.py, add after each send
import time

for msg in all_messages:
    success = send_whatsapp_message(msg.mobile_number, msg.message_content)
    time.sleep(5)  # 5 second delay between messages
```

#### Wait Out the Ban
- Temporary bans last 2-24 hours
- Avoid automated sending during ban
- Switch to simulation mode temporarily

#### Use Different Account
- Create a separate WhatsApp account for testing
- Use a virtual phone number (Google Voice, Burner)
- Don't use your personal WhatsApp

## Issue 6: Invalid Phone Numbers

### Error Message
```
Failed to send message: Invalid JID format
```

### Root Cause
Phone number format incompatible with WhatsApp

### Solutions

#### Use Correct Format
WhatsApp expects: `[country_code][number]@s.whatsapp.net`

Example: `919876543210@s.whatsapp.net`

**The system auto-formats** in `whatsapp_utils.py`:
```python
def format_phone_number(mobile: str, country_code: str = "91") -> str:
    """Removes non-numeric, adds country code"""
    clean_number = re.sub(r'\D', '', str(mobile))
    if not clean_number.startswith(country_code):
        clean_number = country_code + clean_number
    return clean_number
```

#### Change Default Country Code
If not in India, edit `whatsapp_utils.py`:
```python
DEFAULT_COUNTRY_CODE = "1"  # For USA
# or
DEFAULT_COUNTRY_CODE = "44"  # For UK
# or
DEFAULT_COUNTRY_CODE = "61"  # For Australia
```

#### Validate Numbers Before Upload
In Excel file, use correct format:
```
✅ Correct: 9876543210 (10 digits)
✅ Correct: 919876543210 (with country code)
❌ Wrong: +91-9876543210 (symbols will be stripped)
❌ Wrong: 98765 (too short)
```

## Issue 7: Message Delivery Status Unknown

### Symptoms
- Messages show as "sent" in database
- But delivery_status is "unknown" or NULL
- Admin dashboard shows high "unknown" count

### Root Cause
WhatsApp doesn't always send delivery receipts, or bridge doesn't capture them

### Solutions

#### This is Normal for Simulation Mode
If bridge is disconnected, delivery status will always be unknown.

**Check**: Dashboard → WhatsApp Status should show "Connected"

#### Enable Delivery Receipts in WhatsApp
On your phone:
1. Open WhatsApp Settings
2. Account → Privacy
3. Enable "Read Receipts"
4. Enable "Last Seen"

#### Wait for Receipt
Delivery status updates asynchronously:
- Can take 1-5 minutes
- Depends on recipient's connection
- Some recipients disable read receipts

#### Check Message History
```sql
-- Check delivery status distribution
sqlite3 backend/scheduler.db "SELECT delivery_status, COUNT(*) FROM scheduled_messages GROUP BY delivery_status;"
```

## Issue 8: Device Limit Reached

### Error Message
```
Failed to link device: Maximum number of devices reached
```

### Root Cause
WhatsApp limits linked devices to 4 (phone + 4 others)

### Solutions

#### Remove Old Devices
On your phone:
1. WhatsApp Settings
2. Linked Devices
3. Tap on old device
4. "Log Out"

#### Use Existing Session
Don't delete `store/whatsapp.db` if you have a working session

## Issue 9: Bridge Disconnects After Some Time

### Symptoms
- Bridge works initially
- After hours/days, stops responding
- Need to restart frequently

### Root Cause
1. WhatsApp requires periodic re-authentication
2. Network issues
3. Memory leaks in long-running process

### Solutions

#### Periodic Restart (Temporary Fix)
Use cron job to restart daily:
```bash
# Add to crontab
0 2 * * * pkill -f "whatsapp-bridge" && cd /path/to/backend/whatsapp-mcp/whatsapp-bridge && nohup go run main.go &
```

#### Monitor Bridge Health
System has built-in health check (runs every 5 minutes):
```python
# In scheduler.py
def check_bridge_health():
    """Periodically check WhatsApp bridge health"""
    global whatsapp_bridge_available
    is_available, status_msg = check_whatsapp_bridge_status()
    # Logs status changes
```

#### Use Process Manager
For production, use PM2 or systemd:

**PM2 Example**:
```bash
npm install -g pm2
pm2 start "go run main.go" --name whatsapp-bridge --cwd /path/to/bridge
pm2 save
pm2 startup
```

**Systemd Example**:
```ini
# /etc/systemd/system/whatsapp-bridge.service
[Unit]
Description=WhatsApp MCP Bridge
After=network.target

[Service]
Type=simple
User=youruser
WorkingDirectory=/path/to/backend/whatsapp-mcp/whatsapp-bridge
ExecStart=/usr/local/go/bin/go run main.go
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable:
```bash
sudo systemctl enable whatsapp-bridge
sudo systemctl start whatsapp-bridge
sudo systemctl status whatsapp-bridge
```

## Diagnostic Commands

### Check Bridge Status
```bash
# From anywhere in your system
curl http://localhost:8080/api/status

# Expected response
{"status": "connected", "message": "WhatsApp bridge is running"}
```

### Check Message Database
```bash
cd backend/whatsapp-mcp/whatsapp-bridge
sqlite3 store/messages.db

# Useful queries
SELECT COUNT(*) FROM messages;
SELECT COUNT(*) FROM chats;
SELECT * FROM messages ORDER BY timestamp DESC LIMIT 10;
.quit
```

### Check Scheduler Database
```bash
cd backend
sqlite3 scheduler.db

# Check scheduled messages
SELECT status, COUNT(*) FROM scheduled_messages GROUP BY status;

# Check failed messages
SELECT * FROM scheduled_messages WHERE status='failed';

# Check retry counts
SELECT retry_count, COUNT(*) FROM scheduled_messages GROUP BY retry_count;
.quit
```

### Check Backend Logs
```bash
# In terminal where uvicorn is running
# Look for:
✓ WhatsApp bridge detected: Bridge is running and connected
✗ WhatsApp bridge not available: Cannot connect to bridge
```

### Check Frontend Console
Open browser DevTools → Console, look for:
```javascript
WhatsApp Status: {status: "connected", message: "..."}
// or
Failed to fetch WhatsApp status
```

## Prevention Best Practices

### 1. Stable Network
- Use wired connection for bridge server
- Ensure stable internet during QR scan
- Avoid VPNs that might be blocked

### 2. Dedicated Device
- Don't use personal WhatsApp for testing
- Consider a dedicated test number
- Separate development from production accounts

### 3. Regular Maintenance
- Update whatsmeow library monthly
- Monitor bridge logs daily
- Clear old message data periodically

### 4. Rate Limiting
- Don't send more than 100 messages/hour
- Add delays between messages (3-5 seconds)
- Respect WhatsApp's usage policies

### 5. Error Monitoring
- Check admin dashboard daily
- Review failed message patterns
- Monitor retry success rates

## When to Use Simulation Mode

Simulation mode is perfectly acceptable for:

✅ **Development & Testing**
- Developing new features
- Testing UI components
- Debugging application logic
- Training users on the system

✅ **Demo & Presentations**
- Showing system to stakeholders
- Recording tutorial videos
- Testing workflows without side effects

✅ **Data Validation**
- Verifying Excel uploads
- Checking message templates
- Testing scheduling logic

❌ **Not Suitable For**:
- Production message sending
- Real customer communications
- Actual course notifications

## Alternative Solutions

If the free WhatsApp MCP bridge proves too unreliable for production:

### Option 1: Twilio WhatsApp API (Paid)
- **Cost**: ~$0.005 per message
- **Reliability**: Enterprise-grade
- **Setup**: 15 minutes
- **File created**: `backend/twilio_whatsapp.py`

### Option 2: WhatsApp Cloud API (Meta)
- **Cost**: Free for first 1,000 conversations/month
- **Reliability**: Official API
- **Setup**: Business verification required

### Option 3: Other Providers
- Vonage (formerly Nexmo)
- MessageBird
- Infobip

All provide official WhatsApp Business API access.

## Getting Help

If you're still stuck:

1. **Check Logs**:
   - Backend: Terminal where `uvicorn` is running
   - Bridge: Terminal where `go run main.go` is running
   - Frontend: Browser DevTools console

2. **System Health**:
   - Dashboard → Check API Status
   - Dashboard → Check WhatsApp Status
   - Admin Panel → Review delivery metrics

3. **Community Resources**:
   - WhatsApp MCP GitHub: https://github.com/lharries/whatsapp-mcp/issues
   - whatsmeow Library: https://github.com/tulir/whatsmeow

4. **Fallback**:
   - Use simulation mode for development
   - Consider paid alternatives for production
   - System works fully without actual WhatsApp sending

## Quick Reference: Common Error Codes

| Error Code | Meaning | Solution |
|------------|---------|----------|
| 405 | Client outdated | Update whatsmeow library |
| 1006 | WebSocket abnormal closure | Restart bridge, check network |
| 401 | Authentication failed | Delete session, re-scan QR |
| 403 | Rate limited / banned | Wait 24h, reduce frequency |
| 404 | Bridge not found | Start bridge server |
| 500 | Internal server error | Check bridge logs |

## Summary

The WhatsApp MCP bridge is a free, self-hosted solution that:

**Pros**:
- ✅ Free and open-source
- ✅ No per-message costs
- ✅ Complete message history
- ✅ Privacy-friendly (self-hosted)

**Cons**:
- ❌ Requires maintenance
- ❌ Can be unstable
- ❌ Against WhatsApp ToS (unofficial)
- ❌ May get blocked/banned

**Recommendation**:
- **Development**: Perfect for free testing
- **Production**: Consider official APIs (Twilio, WhatsApp Cloud API)
- **Current State**: System works fully in simulation mode while you decide

The Course Automation System is designed to work gracefully regardless of WhatsApp bridge status, ensuring your workflow continues uninterrupted! 🎓
