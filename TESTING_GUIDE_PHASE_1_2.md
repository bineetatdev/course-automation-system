# Testing Guide: Phase 1 & 2 WhatsApp Integration

## 🚀 Quick Start Testing

### Prerequisites
- Python 3.x with virtual environment
- Node.js and npm
- Go (for WhatsApp bridge)
- WhatsApp account with mobile app

---

## Step 1: Install Backend Dependencies

```bash
cd backend
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

**Expected output:**
```
Successfully installed requests-2.31.0 ...
```

---

## Step 2: Test Without WhatsApp Bridge (Simulation Mode)

### 2a. Start Backend Only
```bash
cd backend
uvicorn main:app --reload --port 8000
```

**Expected logs:**
```
INFO:scheduler:✗ WhatsApp bridge not available: Cannot connect to WhatsApp bridge on port 8080
WARNING:scheduler:Messages will be SIMULATED until bridge is running
INFO:scheduler:Message scheduler started
INFO:     Uvicorn running on http://127.0.0.1:8000
```

✅ **This is GOOD** - System works in simulation mode

### 2b. Test Status Endpoint
```bash
curl http://localhost:8000/whatsapp/status
```

**Expected response:**
```json
{
  "connected": false,
  "status": "disconnected",
  "message": "Cannot connect to WhatsApp bridge on port 8080",
  "bridge_url": "http://localhost:8080"
}
```

### 2c. Start Frontend
In a new terminal:
```bash
cd frontend
npm start
```

Opens at `http://localhost:3000`

### 2d. Check Dashboard
1. Open `http://localhost:3000`
2. Should see "WhatsApp Bridge Status" section
3. Status should show: **"Disconnected"** (orange indicator)
4. Alert: "⚠ Messages will be SIMULATED until bridge is connected"
5. Shows command to start bridge

✅ **Test Passed:** System gracefully handles missing bridge

---

## Step 3: Test With WhatsApp Bridge (Real Mode)

### 3a. Start WhatsApp Bridge
In a new terminal:
```bash
cd backend/whatsapp-mcp/whatsapp-bridge
go run main.go
```

**First time only:**
- QR code will be displayed in terminal
- Open WhatsApp on your mobile
- Go to Settings > Linked Devices
- Tap "Link a Device"
- Scan the QR code

**Expected after scanning:**
```
INFO: Successfully authenticated
INFO: Starting message sync...
INFO: Listening on :8080
```

### 3b. Verify Bridge is Running
```bash
curl http://localhost:8080/api/health
```

**Expected:** Some response (or connection refused if not working)

### 3c. Check Backend Logs
Wait 5 minutes (or restart backend) and check logs:
```
INFO:scheduler:✓ WhatsApp bridge is now available: WhatsApp bridge is running
INFO:scheduler:Messages will be sent via WhatsApp MCP
```

Or restart backend to see immediate detection:
```bash
# Stop backend (Ctrl+C) and restart
uvicorn main:app --reload --port 8000
```

**Expected logs:**
```
INFO:scheduler:✓ WhatsApp bridge detected: WhatsApp bridge is running
INFO:scheduler:Messages will be sent via WhatsApp MCP
```

### 3d. Check Frontend Status
1. Refresh dashboard (`http://localhost:3000`)
2. Or wait 30 seconds for auto-refresh
3. Status should now show: **"Connected"** (green indicator)
4. Alert: "✓ WhatsApp messages will be sent via real API"

✅ **Test Passed:** System detects bridge automatically

---

## Step 4: Test Real Message Sending

### 4a. Check Test Endpoint
```bash
curl -X POST http://localhost:8000/whatsapp/test-send
```

**IMPORTANT:** Edit `backend/main.py` line 429 first:
```python
test_mobile = "919308766495"  # Replace with YOUR test number
```

**Expected response:**
```json
{
  "success": true,
  "message": "Message sent successfully",
  "recipient": "919308766495"
}
```

**Check WhatsApp:** You should receive the test message!

### 4b. Test via Frontend UI

1. Go to "Upload Course Data"
2. Upload sample Excel file
3. Go to "Registrations & Messaging"
4. Select a course
5. Keep default template or customize
6. Check "Send only to students who have paid"
7. Click "Send Now"

**Backend logs should show:**
```
INFO:whatsapp_utils:Formatted mobile: 9308766495 -> 919308766495
INFO:whatsapp_utils:Sending WhatsApp message to 919308766495
INFO:whatsapp_utils:Successfully sent WhatsApp message to 919308766495
INFO:scheduler:Successfully sent message to Asim
```

**Check WhatsApp:** Recipient should receive actual message!

---

## Step 5: Test Phone Number Formatting

### 5a. Test Various Formats
Create a test script `test_phone.py`:
```python
from backend.whatsapp_utils import format_phone_number, validate_phone_number

test_numbers = [
    "9308766495",
    "+91 9308766495",
    "93087-66495",
    "+91-930-876-6495",
    "123",  # Invalid
    "12345678901234567890"  # Too long
]

for num in test_numbers:
    valid = validate_phone_number(num)
    if valid:
        formatted = format_phone_number(num)
        print(f"✓ {num} -> {formatted}")
    else:
        print(f"✗ {num} -> INVALID")
```

Run:
```bash
cd backend
python test_phone.py
```

**Expected output:**
```
✓ 9308766495 -> 919308766495
✓ +91 9308766495 -> 919308766495
✓ 93087-66495 -> 919308766495
✓ +91-930-876-6495 -> 919308766495
✗ 123 -> INVALID
✗ 12345678901234567890 -> INVALID
```

---

## Step 6: Test Fallback Behavior

### 6a. Stop Bridge While System Running
1. With backend and frontend running
2. Stop the WhatsApp bridge (Ctrl+C)
3. Wait 5 minutes for health check
4. Or schedule a message immediately

**Backend logs:**
```
WARNING:scheduler:WhatsApp bridge connection lost, falling back to simulation mode
INFO:scheduler:[SIMULATED] Sending WhatsApp to 9308766495: Hello!
```

**Frontend:**
- Status changes to "Disconnected" (orange)
- Alert: "⚠ Messages will be SIMULATED"

### 6b. Restart Bridge
1. Start bridge again: `cd backend/whatsapp-mcp/whatsapp-bridge && go run main.go`
2. Wait 5 minutes for health check
3. Or schedule a message

**Backend logs:**
```
INFO:scheduler:✓ WhatsApp bridge is now available: WhatsApp bridge is running
```

**Frontend:**
- Status changes back to "Connected" (green)
- No page reload needed!

✅ **Test Passed:** Seamless fallback and recovery

---

## Step 7: Test Message Scheduling

### 7a. Schedule Future Message
1. Go to "Registrations & Messaging"
2. Select course
3. Set "Schedule Time" to 2 minutes from now
4. Click "Schedule Messages"

### 7b. Monitor Processing
1. Go to "Message History"
2. Check "Scheduled Messages" tab
3. See pending messages

### 7c. Wait for Scheduled Time
After 2 minutes:
1. Backend logs show processing
2. Messages change to "sent" status
3. Appear in "Message History" tab

**With Bridge:**
```
INFO:scheduler:Found 3 pending messages to process
INFO:whatsapp_utils:Sending WhatsApp message to 919308766495
INFO:scheduler:Successfully sent message to Asim
```

**Without Bridge:**
```
INFO:scheduler:Found 3 pending messages to process
INFO:scheduler:[SIMULATED] Sending WhatsApp to 919308766495: Hello!
```

---

## Step 8: API Documentation

### 8a. Open Swagger UI
```
http://localhost:8000/docs
```

### 8b. Test Endpoints
- `GET /whatsapp/status` - Check bridge status
- `POST /whatsapp/test-send` - Send test message
- `GET /scheduled-messages` - View scheduled
- `GET /message-history` - View history
- `POST /send-messages` - Schedule messages

---

## 🎯 Test Checklist

### Backend Tests
- [ ] Backend starts without errors
- [ ] Detects missing bridge (logs warning)
- [ ] Detects available bridge (logs success)
- [ ] `/whatsapp/status` returns correct status
- [ ] Phone number validation works
- [ ] Phone number formatting works
- [ ] Messages sent via bridge (real mode)
- [ ] Messages simulated without bridge
- [ ] Health check runs every 5 minutes
- [ ] Fallback to simulation on bridge failure
- [ ] Recovery when bridge comes back online

### Frontend Tests
- [ ] Dashboard loads successfully
- [ ] WhatsApp status component displays
- [ ] Shows "Disconnected" without bridge
- [ ] Shows "Connected" with bridge
- [ ] Auto-refreshes every 30 seconds
- [ ] Manual refresh button works
- [ ] Displays helpful error messages
- [ ] Shows setup instructions
- [ ] Color indicators work correctly

### Integration Tests
- [ ] Schedule message and it sends
- [ ] Message appears in history
- [ ] Real WhatsApp message received
- [ ] Failed messages marked as failed
- [ ] Bridge connection loss handled gracefully
- [ ] Bridge recovery handled automatically

---

## 🐛 Troubleshooting

### Issue: "Cannot connect to WhatsApp bridge"

**Check:**
```bash
lsof -i :8080  # Check if port 8080 is in use
```

**Solution:**
```bash
cd backend/whatsapp-mcp/whatsapp-bridge
go run main.go
```

### Issue: "Invalid phone number"

**Check format:**
- Must have at least 10 digits
- Can contain spaces, dashes, parentheses
- Country code optional (auto-added)

**Example valid formats:**
- 9308766495
- +91 9308766495
- (930) 876-6495

### Issue: Bridge disconnects

**Solutions:**
1. Check internet connection
2. Verify WhatsApp account not logged out
3. Check linked devices on mobile WhatsApp
4. Restart bridge if needed

### Issue: Messages not sending

**Check:**
1. Bridge status: `curl http://localhost:8000/whatsapp/status`
2. Backend logs for errors
3. Phone number format
4. scheduled_time not in future
5. Status is "pending" not "sent"

---

## 📊 Expected Performance

### Response Times
- Status check: < 100ms
- Message scheduling: < 200ms
- Message sending (real): 1-3 seconds
- Bridge health check: < 500ms

### Resource Usage
- Backend: ~100MB RAM
- Frontend: ~200MB RAM
- Bridge: ~50MB RAM
- Database: < 10MB (small dataset)

---

## ✅ Success Criteria

### Phase 1 Success
- ✅ Backend integrates with WhatsApp MCP
- ✅ Automatic bridge detection works
- ✅ Fallback to simulation works
- ✅ Real messages sent when bridge available
- ✅ Phone numbers validated and formatted
- ✅ All logs clear and informative

### Phase 2 Success
- ✅ UI shows bridge status
- ✅ Auto-refresh works
- ✅ Manual refresh works
- ✅ Color coding correct
- ✅ Helpful alerts displayed
- ✅ Instructions shown when needed

---

## 🎉 Final Verification

Run all these commands to verify complete setup:

```bash
# 1. Backend running
curl http://localhost:8000/health
# Expected: {"status": "healthy", ...}

# 2. WhatsApp status
curl http://localhost:8000/whatsapp/status
# Expected: {"connected": true, ...}

# 3. Frontend running
curl http://localhost:3000
# Expected: HTML response

# 4. Bridge running
curl http://localhost:8080/api/health
# Expected: Some response

# 5. Database exists
ls backend/course_automation.db
# Expected: File exists
```

**All 5 checks passed?** 🎉 **System is fully operational!**

---

## 📞 Need Help?

1. Check logs in backend terminal
2. Review `WHATSAPP_INTEGRATION_GUIDE.md`
3. Check Swagger UI: `http://localhost:8000/docs`
4. Verify all services running
5. Check documentation in root folder

---

**Happy Testing! 🚀**

Phase 1 & 2 are production-ready for WhatsApp integration.
