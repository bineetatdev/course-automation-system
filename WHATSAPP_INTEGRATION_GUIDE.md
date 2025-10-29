# WhatsApp Integration Guide - Phase 1 Complete

## 🎉 Overview

The Course Automation System now integrates with WhatsApp MCP to send real WhatsApp messages to students. The system automatically detects if the WhatsApp bridge is available and seamlessly switches between real sending and simulation mode.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Course Automation Backend                     │
│                                                                   │
│  ┌──────────────┐      ┌─────────────────┐                     │
│  │  Scheduler   │─────▶│ whatsapp_utils  │                     │
│  │  (APScheduler)│      │                 │                     │
│  └──────────────┘      │ • Validation    │                     │
│         │               │ • Formatting    │                     │
│         │               │ • API Calls     │                     │
│         ▼               └────────┬────────┘                     │
│  ┌──────────────┐               │                              │
│  │   Database   │               │ HTTP POST                    │
│  │   (SQLite)   │               ▼                              │
│  └──────────────┘      ┌─────────────────┐                     │
│                        │  WhatsApp MCP   │                     │
└────────────────────────│     Bridge      │─────────────────────┘
                         │  :8080/api      │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │   WhatsApp Web  │
                         │      API        │
                         └─────────────────┘
```

## 📁 New Files Added

### 1. `backend/whatsapp_utils.py`
Utility module for WhatsApp integration containing:

**Functions:**
- `format_phone_number(mobile, country_code)` - Formats phone numbers for WhatsApp
- `validate_phone_number(mobile)` - Validates phone number format
- `send_whatsapp_message_via_mcp(mobile, message)` - Sends message via MCP API
- `check_whatsapp_bridge_status()` - Checks if bridge is running
- `send_file_via_whatsapp(mobile, file_path)` - Sends files via WhatsApp

**Example Usage:**
```python
from whatsapp_utils import send_whatsapp_message_via_mcp, format_phone_number

# Format phone number
formatted = format_phone_number("9308766495")  # Returns: "919308766495"

# Send message
success, message = send_whatsapp_message_via_mcp("919308766495", "Hello!")
```

## 🔧 Modified Files

### 1. `backend/scheduler.py`
**Changes:**
- Imports WhatsApp utilities
- Adds `whatsapp_bridge_available` flag
- `send_whatsapp_message()` now uses real MCP API
- Auto-detects bridge availability on startup
- Falls back to simulation if bridge is unavailable
- Periodic health check (every 5 minutes)

**Key Features:**
- ✅ Automatic bridge detection
- ✅ Graceful fallback to simulation
- ✅ Phone number validation
- ✅ Connection error handling
- ✅ Status logging

### 2. `backend/main.py`
**New Endpoints:**

#### `GET /whatsapp/status`
Check WhatsApp bridge connection status

**Response:**
```json
{
  "connected": true,
  "status": "connected",
  "message": "WhatsApp bridge is running",
  "bridge_url": "http://localhost:8080"
}
```

#### `POST /whatsapp/test-send`
Test endpoint to send a test message

**Response:**
```json
{
  "success": true,
  "message": "Message sent successfully",
  "recipient": "919308766495"
}
```

### 3. `backend/requirements.txt`
**Added:**
- `requests==2.31.0` - For HTTP API calls to WhatsApp bridge

## 🚀 Setup Instructions

### Step 1: Install Dependencies

```bash
cd backend
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
```

### Step 2: Start WhatsApp Bridge

```bash
cd backend/whatsapp-mcp/whatsapp-bridge
go run main.go
```

**First time setup:**
- Scan QR code with WhatsApp mobile app
- Wait for authentication to complete
- Bridge will start on `http://localhost:8080`

### Step 3: Start Backend Server

```bash
cd backend
uvicorn main:app --reload --port 8000
```

**Expected output:**
```
INFO:     Application startup complete.
INFO:scheduler:✓ WhatsApp bridge detected: WhatsApp bridge is running
INFO:scheduler:Messages will be sent via WhatsApp MCP
INFO:scheduler:Message scheduler started
INFO:     Uvicorn running on http://127.0.0.1:8000
```

**If bridge is not running:**
```
WARNING:scheduler:✗ WhatsApp bridge not available: Cannot connect to WhatsApp bridge on port 8080
WARNING:scheduler:Messages will be SIMULATED until bridge is running
```

### Step 4: Verify Integration

**Option 1: Check Status via API**
```bash
curl http://localhost:8000/whatsapp/status
```

**Option 2: Check Swagger UI**
Visit `http://localhost:8000/docs` and test the `/whatsapp/status` endpoint

**Option 3: Send Test Message**
```bash
curl -X POST http://localhost:8000/whatsapp/test-send
```

## 📱 Phone Number Format

### Supported Formats

The system automatically handles various phone number formats:

| Input Format | Output Format | Example |
|-------------|---------------|---------|
| 9308766495 | 919308766495 | ✅ |
| +91 9308766495 | 919308766495 | ✅ |
| 93087-66495 | 919308766495 | ✅ |
| +91-930-876-6495 | 919308766495 | ✅ |

### Configuration

Default country code is **91** (India). To change:

Edit `backend/whatsapp_utils.py`:
```python
DEFAULT_COUNTRY_CODE = "1"  # For USA
DEFAULT_COUNTRY_CODE = "44"  # For UK
DEFAULT_COUNTRY_CODE = "61"  # For Australia
```

## 🔄 Message Sending Flow

### 1. User Creates Scheduled Message
```
User → Frontend → POST /send-messages → Database (status: pending)
```

### 2. Scheduler Processes Message
```
Every 1 minute:
  1. Query messages where status='pending' AND scheduled_time <= now
  2. Validate phone number
  3. Format phone number (add country code)
  4. Check if WhatsApp bridge is available
  5. Send via MCP API (or simulate)
  6. Update status to 'sent' or 'failed'
  7. Create MessageHistory record
```

### 3. Bridge Health Check
```
Every 5 minutes:
  1. Check bridge connectivity
  2. Update whatsapp_bridge_available flag
  3. Log status changes
```

## 📊 Logs and Monitoring

### Success Log
```
INFO:whatsapp_utils:Formatted mobile: 9308766495 -> 919308766495
INFO:whatsapp_utils:Sending WhatsApp message to 919308766495
INFO:whatsapp_utils:Successfully sent WhatsApp message to 919308766495
INFO:scheduler:Successfully sent message to Asim
```

### Failure Log (Bridge Down)
```
ERROR:whatsapp_utils:Cannot connect to WhatsApp bridge. Is it running on port 8080?
WARNING:scheduler:WhatsApp bridge connection lost, falling back to simulation mode
INFO:scheduler:[SIMULATED] Sending WhatsApp to 9308766495: Hello!
```

### Invalid Phone Number
```
ERROR:whatsapp_utils:Invalid phone number format: 123
ERROR:scheduler:Invalid phone number: 123
```

## 🧪 Testing Guide

### Test 1: Check Bridge Status
```bash
# Backend should be running
curl http://localhost:8000/whatsapp/status

# Expected: {"connected": true, "status": "connected", ...}
```

### Test 2: Send Test Message
**Before running, edit `main.py` line 429 with your test number**

```bash
curl -X POST http://localhost:8000/whatsapp/test-send
```

### Test 3: Schedule Real WhatsApp Message

1. Start backend (with WhatsApp bridge running)
2. Open frontend `http://localhost:3000`
3. Upload course data
4. Go to "Registrations & Messaging"
5. Select a course
6. Customize message template
7. Click "Send Now"
8. Check backend logs for success message
9. Check WhatsApp for actual message delivery

### Test 4: Fallback to Simulation

1. Stop WhatsApp bridge
2. Wait 5 minutes (or restart backend)
3. Schedule a message
4. Check logs - should show "[SIMULATED]"

### Test 5: Bridge Recovery

1. Start WhatsApp bridge while backend is running
2. Wait 5 minutes for health check
3. Check logs for "✓ WhatsApp bridge is now available"
4. Schedule a message - should send via real API

## ⚙️ Configuration Options

### Change Country Code
Edit `backend/whatsapp_utils.py`:
```python
DEFAULT_COUNTRY_CODE = "91"  # Change to your country code
```

### Change API URL
Edit `backend/whatsapp_utils.py`:
```python
WHATSAPP_API_BASE_URL = "http://localhost:8080/api"  # Change if needed
```

### Change Health Check Interval
Edit `backend/scheduler.py`:
```python
scheduler.add_job(
    func=check_bridge_health,
    trigger=IntervalTrigger(minutes=5),  # Change interval here
    ...
)
```

### Change Message Processing Interval
Edit `backend/scheduler.py`:
```python
scheduler.add_job(
    func=process_scheduled_messages,
    trigger=IntervalTrigger(minutes=1),  # Change interval here
    ...
)
```

## 🛠️ Troubleshooting

### Issue: "Cannot connect to WhatsApp bridge"

**Solutions:**
1. Check if bridge is running: `lsof -i :8080`
2. Start the bridge: `cd backend/whatsapp-mcp/whatsapp-bridge && go run main.go`
3. Check firewall settings
4. Verify bridge URL in `whatsapp_utils.py`

### Issue: "Invalid phone number format"

**Solutions:**
1. Check phone number in Excel has at least 10 digits
2. Remove special characters manually if validation fails
3. Verify country code is correct
4. Check `validate_phone_number()` logic in `whatsapp_utils.py`

### Issue: Messages stay in "pending" status

**Solutions:**
1. Check scheduler is running (should see logs every minute)
2. Verify scheduled_time is not in the future
3. Check database: `sqlite3 backend/course_automation.db "SELECT * FROM scheduled_messages;"`
4. Review backend logs for errors

### Issue: Bridge disconnects frequently

**Solutions:**
1. Check WhatsApp Web connection on mobile
2. Verify stable internet connection
3. Restart bridge if needed
4. Check if device is removed from WhatsApp linked devices

### Issue: "Message sent successfully" but not received

**Solutions:**
1. Verify phone number is active on WhatsApp
2. Check if number is in correct international format
3. Verify WhatsApp account is not banned/restricted
4. Check WhatsApp bridge logs for errors

## 📈 Next Steps (Future Phases)

### Phase 2: Enhanced Phone Validation
- [ ] Multiple country support
- [ ] Phone number lookup/verification
- [ ] International format display in UI

### Phase 3: Persistent Storage
- [ ] Store courses in database (not memory)
- [ ] Store registrations in database
- [ ] Auto-reload data on server restart

### Phase 4: Error Handling & Retry
- [ ] Automatic retry for failed messages
- [ ] Exponential backoff strategy
- [ ] Delivery reports and confirmations
- [ ] Failed message alerts

### Phase 5: Admin Panel
- [ ] WhatsApp connection status in UI
- [ ] Manual bridge connection management
- [ ] Message delivery analytics
- [ ] System health dashboard

## 🎯 Key Benefits

✅ **Real WhatsApp Integration** - Actual message delivery via WhatsApp Web API
✅ **Automatic Fallback** - Seamless switch to simulation if bridge is down
✅ **Phone Validation** - Prevents sending to invalid numbers
✅ **Auto-formatting** - Handles various phone number formats
✅ **Health Monitoring** - Periodic bridge connectivity checks
✅ **Error Handling** - Graceful error messages and logging
✅ **Easy Testing** - Test endpoints for quick validation

## 📞 Support

For issues or questions:
1. Check logs in backend terminal
2. Verify bridge is running with QR code scanned
3. Test with `/whatsapp/status` endpoint
4. Review this guide for troubleshooting steps

---

**Phase 1 Complete! ✨**
Your system can now send real WhatsApp messages to students.
