# Quick Start Guide - Course Automation with Messaging & Scheduler

## 🚀 Features Implemented

### ✅ Core Features
- Course and registration data upload via Excel
- Student registration management
- Editable message templates
- Payment status filtering
- **NEW:** SQLite database for persistent storage
- **NEW:** Automatic message scheduler
- **NEW:** Message history tracking
- **NEW:** Scheduled message delivery
- **NEW:** Status tracking (pending, sent, failed)

## 📋 Prerequisites

1. Python 3.x
2. Node.js and npm
3. Virtual environment activated

## 🛠️ Installation & Setup

### Step 1: Install Backend Dependencies

```bash
cd backend
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

This installs:
- FastAPI, Uvicorn
- Pandas, OpenPyXL (Excel handling)
- SQLAlchemy (Database)
- APScheduler (Message scheduling)

### Step 2: Install Frontend Dependencies

```bash
cd ../frontend
npm install
```

## ▶️ Running the Application

### Terminal 1: Start Backend

```bash
cd backend
source venv/bin/activate
uvicorn main:app --reload --port 8000
```

**Expected output:**
```
INFO:     Application startup complete.
INFO:scheduler:Message scheduler started
INFO:     Uvicorn running on http://127.0.0.1:8000
```

The scheduler starts automatically and runs every minute.

### Terminal 2: Start Frontend

```bash
cd frontend
npm start
```

Frontend will open at `http://localhost:3000`

## 🧪 Testing the New Features

### Test 1: Upload Course Data with Registrations

1. Open `http://localhost:3000`
2. Click **"Upload Course Data"** in navigation
3. Select `sample-courses.xlsx` from the frontend folder
4. Click **"Upload Excel File"**
5. Verify you see:
   - 3 courses loaded
   - 3 registrations loaded
   - Tables showing the data

**Expected:** Success message with course and registration counts

### Test 2: Send Immediate Messages (Database Storage)

1. Click **"Registrations & Messaging"**
2. Select **"Meditation Course"** from dropdown
3. See 3 registered students (1 Paid, 2 Not Paid)
4. Keep default message template or customize:
   ```
   Dear {name}, Welcome to {course}! Your instructor {teacher} is excited to have you. See you in class!
   ```
5. Check **"Send only to students who have paid"** ✓
6. Leave **"Schedule Time"** empty (for immediate sending)
7. Select **"WhatsApp"** as message type
8. Click **"Send Now (1 recipients)"**

**Expected:**
- Success message showing 1 message queued
- Message saved to database
- In 1 minute, scheduler will process it

### Test 3: View Message History & Scheduler

1. Click **"Message History"** in navigation
2. See statistics cards:
   - Total Scheduled
   - Pending (should show 1)
   - Sent
   - Failed
3. Click **"Scheduled Messages"** tab
4. See your pending message with:
   - Student name: Asim
   - Status: pending
   - Scheduled time: current time
5. Wait 1 minute and click **"🔄 Refresh"**

**Expected:**
- Message status changes to "sent"
- Message appears in "Message History" tab
- Pending count decreases, Sent count increases

### Test 4: Schedule Future Messages

1. Go to **"Registrations & Messaging"**
2. Select **"Meditation Course"**
3. Uncheck **"Send only to students who have paid"** (send to all 3)
4. **Set Schedule Time** to 2 minutes from now
   - Use the datetime picker
5. Click **"Schedule Messages (3 recipients)"**

**Expected:**
- Success message: "Scheduled 3 messages for sending"
- Shows scheduled time

6. Go to **"Message History"**
7. See 3 messages in "Scheduled Messages" tab with status "pending"
8. Wait for scheduled time to pass
9. Refresh page

**Expected:**
- All 3 messages change to "sent"
- Messages move to "Message History" tab
- Console logs show scheduler activity

### Test 5: Delete Pending Messages

1. Schedule some messages for future (e.g., 10 minutes from now)
2. Go to **"Message History"**
3. In **"Scheduled Messages"** tab, find pending messages
4. Click **"Delete"** button next to a pending message
5. Confirm deletion

**Expected:**
- Message removed from scheduled list
- Pending count decreases

### Test 6: View Scheduler Logs

In the backend terminal, watch for scheduler activity:

```
INFO:scheduler:Found 3 pending messages to process
INFO:scheduler:Sending WhatsApp to 9308766495: Dear Asim, Welcome to Meditation Course!...
INFO:scheduler:Successfully sent message to Asim
INFO:scheduler:Sending WhatsApp to 9308766445: Dear Priyanka ji, Welcome to Meditation Course!...
INFO:scheduler:Successfully sent message to Priyanka ji
INFO:scheduler:Sending WhatsApp to 9308666495: Dear Mike Johnson, Welcome to Meditation Course!...
INFO:scheduler:Successfully sent message to Mike Johnson
```

## 📊 API Documentation

Visit `http://localhost:8000/docs` to see interactive API documentation (Swagger UI)

### Key Endpoints:

- `POST /upload-course-excel` - Upload Excel with courses & registrations
- `POST /send-messages` - Send/schedule messages
- `GET /scheduled-messages` - View all scheduled messages
- `GET /message-history` - View sent message history
- `GET /message-stats` - Get statistics
- `DELETE /scheduled-messages/{id}` - Delete pending message

## 🗄️ Database

**Location:** `backend/course_automation.db`

**Tables:**
- `scheduled_messages` - Queued messages (pending, sent, failed)
- `message_history` - Archive of sent messages

**Access Database:**
```bash
cd backend
sqlite3 course_automation.db
```

**Useful SQL queries:**
```sql
-- View all scheduled messages
SELECT * FROM scheduled_messages;

-- View pending messages
SELECT * FROM scheduled_messages WHERE status = 'pending';

-- View message history
SELECT * FROM message_history;

-- Count by status
SELECT status, COUNT(*) FROM scheduled_messages GROUP BY status;
```

## ⏰ Scheduler Behavior

- **Runs:** Every 1 minute
- **Checks:** Messages with status = "pending" and scheduled_time <= now
- **Actions:**
  1. Simulates sending message
  2. Updates status to "sent"
  3. Sets sent_at timestamp
  4. Creates history record
  5. Logs activity

**Note:** Messages are currently **simulated** (not actually sent)

## 🔧 Configuration

### Change Scheduler Interval

Edit `backend/scheduler.py`:
```python
scheduler.add_job(
    func=process_scheduled_messages,
    trigger=IntervalTrigger(minutes=1),  # Change this value
    ...
)
```

### Enable Actual Message Sending

Update functions in `backend/scheduler.py`:
```python
def send_whatsapp_message(mobile: str, message: str):
    # Add WhatsApp API integration here
    # Example: Twilio, WhatsApp Cloud API
    pass
```

## 🎯 Message Template Variables

Use these in your templates:
- `{name}` - Student's name
- `{course}` - Course name
- `{teacher}` - Teacher's name

**Example:**
```
Hello {name}! 👋

You're enrolled in {course} with {teacher}.

We're excited to start this journey with you!

Best regards,
Course Team
```

## 📱 Message Types

Select from:
- **WhatsApp** - Send via WhatsApp (requires API integration)
- **Email** - Send via email (requires email service)
- **SMS** - Send via SMS (requires SMS gateway)

## ⚠️ Important Notes

1. **Simulated Sending:** Messages are logged but not actually sent. Integrate with real APIs for production.

2. **Scheduler Auto-Start:** The scheduler starts automatically when the backend server starts.

3. **Database Persistence:** All messages are stored in SQLite. The database persists across server restarts.

4. **Time Zones:** Scheduler uses UTC. Adjust if needed for your timezone.

5. **Concurrent Sending:** SQLite has limited concurrency. For high volume, migrate to PostgreSQL.

## 🐛 Troubleshooting

### Scheduler not running
- Check backend console for "Message scheduler started"
- Verify APScheduler is installed
- Check for Python errors on startup

### Messages stuck in pending
- Wait for next scheduler run (1 minute)
- Check if scheduled_time is in the future
- Review backend logs for errors

### Database errors
- Ensure write permissions in backend folder
- Delete `course_automation.db` to reset (loses all data)
- Check for SQLite conflicts

### Frontend not showing data
- Verify backend is running on port 8000
- Check browser console for errors
- Ensure CORS is configured correctly

## 📚 Documentation Files

- `MESSAGING_GUIDE.md` - Complete messaging feature guide
- `DATABASE_SCHEDULER_GUIDE.md` - Database and scheduler technical details
- `START_SERVERS.md` - Basic server startup instructions
- `QUICK_START_GUIDE.md` - This file

## 🎉 Success Checklist

- [ ] Backend starts without errors
- [ ] Frontend loads at localhost:3000
- [ ] Can upload Excel file
- [ ] Can see registrations by course
- [ ] Can send immediate messages
- [ ] Messages appear in scheduled list
- [ ] Scheduler processes messages after 1 minute
- [ ] Messages move to history after sending
- [ ] Can schedule future messages
- [ ] Can delete pending messages
- [ ] Database file is created
- [ ] All statistics show correct counts

## 🚀 Next Steps for Production

1. **Integrate Real Messaging:**
   - WhatsApp Business API
   - Email service (SendGrid, AWS SES)
   - SMS gateway (Twilio)

2. **Database Migration:**
   - Move from SQLite to PostgreSQL/MySQL
   - Add proper indexing
   - Implement migrations

3. **Add Authentication:**
   - User login system
   - Role-based access
   - Secure API endpoints

4. **Enhance Scheduler:**
   - Retry failed messages
   - Rate limiting
   - Priority queues
   - Delivery reports

5. **Monitoring:**
   - Error tracking
   - Performance monitoring
   - Message delivery analytics
   - Alert system

Enjoy your automated course messaging system! 🎓✉️
