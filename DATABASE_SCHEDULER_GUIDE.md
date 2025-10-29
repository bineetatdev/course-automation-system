# Database & Scheduler Implementation Guide

## Overview
The messaging system now includes:
- **SQLite Database** for persistent message storage
- **Automatic Scheduler** for timed message delivery
- **Message History** tracking
- **Status Management** (pending, sent, failed)

## Database Schema

### Tables

#### 1. scheduled_messages
Stores all messages queued for sending (both immediate and scheduled)

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| attendee_name | String | Student name |
| mobile_number | String | Student mobile number |
| course_name | String | Course name |
| teacher_name | String | Teacher name |
| message_content | Text | Final message text |
| message_template | Text | Original template |
| scheduled_time | DateTime | When to send the message |
| created_at | DateTime | When message was created |
| status | String | pending/sent/failed |
| sent_at | DateTime | When message was actually sent |
| error_message | Text | Error details if failed |
| message_type | String | whatsapp/email/sms |
| payment_status | String | Paid/Not Paid |
| course_fee | Integer | Course fee amount |

#### 2. message_history
Stores successfully sent messages for record-keeping

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| attendee_name | String | Student name |
| mobile_number | String | Student mobile number |
| course_name | String | Course name |
| teacher_name | String | Teacher name |
| message_content | Text | Message text |
| sent_at | DateTime | When sent |
| status | String | sent/failed |
| error_message | Text | Error if any |
| message_type | String | whatsapp/email/sms |
| payment_status | String | Paid/Not Paid |
| course_fee | Integer | Course fee amount |

## Scheduler Functionality

### How It Works

1. **Automatic Startup**: Scheduler starts when the FastAPI server starts
2. **Check Interval**: Runs every 1 minute to check for pending messages
3. **Processing Logic**:
   - Queries all messages with status = "pending"
   - Checks if scheduled_time <= current time
   - Sends messages that are due
   - Updates status to "sent" or "failed"
   - Creates history record for sent messages

### Scheduler Configuration

Located in `backend/scheduler.py`:

```python
# Check for messages every 1 minute
scheduler.add_job(
    func=process_scheduled_messages,
    trigger=IntervalTrigger(minutes=1),
    id='process_messages_job',
    name='Process pending scheduled messages',
    replace_existing=True
)
```

### Message Sending

Currently **simulated** - messages are marked as sent without actual delivery.

To enable real sending, update these functions in `scheduler.py`:

```python
def send_whatsapp_message(mobile: str, message: str):
    # TODO: Add WhatsApp Business API integration
    # Example: Twilio, WhatsApp Cloud API
    pass

def send_email_message(email: str, message: str):
    # TODO: Add email service integration
    # Example: SendGrid, AWS SES, SMTP
    pass
```

## API Endpoints

### Send/Schedule Messages
```
POST /send-messages
Body: {
  "course_name": "Meditation Course",
  "template": "Dear {name}, ...",
  "send_to_paid_only": true,
  "scheduled_time": "2025-10-06T18:00:00",  // Optional, ISO format
  "message_type": "whatsapp"  // whatsapp, email, sms
}
```

**Behavior:**
- If `scheduled_time` is provided: Messages are scheduled for that time
- If `scheduled_time` is null/empty: Messages are queued for immediate sending (next scheduler run)

### Get Scheduled Messages
```
GET /scheduled-messages
Returns: {
  "scheduled": [...],
  "total": 10,
  "pending_count": 5,
  "sent_count": 3,
  "failed_count": 2
}
```

### Get Message History
```
GET /message-history
Returns: {
  "history": [...],
  "total": 50
}
```

### Get Message Statistics
```
GET /message-stats
Returns: {
  "scheduled": {
    "total": 10,
    "pending": 5,
    "sent": 3,
    "failed": 2
  },
  "history": {
    "total": 50
  }
}
```

### Delete Scheduled Message
```
DELETE /scheduled-messages/{message_id}
```
**Note:** Can only delete messages with "pending" status

## Frontend Features

### 1. Registrations & Messaging Page
New features added:
- **Message Type Selector**: Choose WhatsApp, Email, or SMS
- **Schedule Time Picker**: Schedule messages for future delivery
- **Send Now vs Schedule**: Button text changes based on whether time is set

### 2. Message History Page
- **Scheduled Messages Tab**: View all queued messages with status
- **Message History Tab**: View all sent messages
- **Statistics Cards**: Real-time counts of pending, sent, failed messages
- **Auto-refresh**: Page refreshes every 30 seconds
- **Delete Pending**: Remove messages before they're sent
- **Manual Refresh**: Refresh button to update immediately

## Usage Workflow

### Immediate Sending
1. Go to "Registrations & Messaging"
2. Select course
3. Edit message template
4. Choose message type
5. Leave "Schedule Time" empty
6. Click "Send Now"
7. Messages are queued and will be sent in the next minute

### Scheduled Sending
1. Go to "Registrations & Messaging"
2. Select course
3. Edit message template
4. Choose message type
5. **Set "Schedule Time"** to future date/time
6. Click "Schedule Messages"
7. Messages will be sent automatically at the scheduled time

### Monitoring
1. Go to "Message History"
2. View **Scheduled Messages** tab to see pending messages
3. View **Message History** tab to see sent messages
4. Check statistics for overview
5. Delete pending messages if needed

## Database Location

SQLite database file: `backend/course_automation.db`

This file is created automatically on first run and persists all message data.

## Scheduler Logs

The scheduler logs all activities. Check console output when running the backend:

```
INFO:scheduler:Found 5 pending messages to process
INFO:scheduler:Sending WhatsApp to 9308766495: Dear Asim, Welcome to...
INFO:scheduler:Successfully sent message to Asim
```

## Production Considerations

### 1. Message Service Integration

Replace simulated sending with actual services:

**WhatsApp:**
- Twilio API
- WhatsApp Cloud API
- 360dialog

**Email:**
- SendGrid
- AWS SES
- Mailgun
- SMTP server

**SMS:**
- Twilio
- AWS SNS
- Vonage

### 2. Database Migration

For production, consider migrating from SQLite to:
- PostgreSQL
- MySQL
- MongoDB (if preferred)

### 3. Scheduler Improvements

- Add retry logic for failed messages
- Implement rate limiting
- Add priority queues
- Support for message batching
- Delivery reports integration

### 4. Error Handling

- Better error messages
- Email notifications for failed messages
- Dashboard alerts
- Automatic retries with exponential backoff

### 5. Security

- Add authentication/authorization
- Encrypt sensitive data
- Rate limit API endpoints
- Validate phone numbers/emails
- GDPR compliance for message storage

## Troubleshooting

### Messages not sending
- Check scheduler is running (console logs)
- Verify scheduled_time is in the past for immediate sending
- Check message status in database
- Review error_message field for failures

### Database locked errors
- SQLite has limited concurrency
- Consider upgrading to PostgreSQL for production

### Scheduler not starting
- Check FastAPI startup logs
- Verify APScheduler installation
- Ensure no port conflicts

## Testing

### Test Scheduled Sending
1. Schedule a message for 2 minutes from now
2. Go to Message History page
3. Watch the "Pending" count
4. After scheduled time passes, message should move to "Sent"
5. Check logs for confirmation

### Test Immediate Sending
1. Send messages without schedule time
2. Wait 1 minute (next scheduler run)
3. Check Message History
4. Verify messages are marked as sent

## File Structure

```
backend/
├── main.py              # FastAPI app with endpoints
├── database.py          # SQLAlchemy models and session
├── scheduler.py         # APScheduler configuration
├── course_automation.db # SQLite database (auto-created)
└── requirements.txt     # Dependencies
```

## Dependencies Added

```
sqlalchemy==2.0.36      # ORM and database toolkit
apscheduler==3.10.4     # Background job scheduler
```
