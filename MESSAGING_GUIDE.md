# Course Registration & Messaging Guide

## Overview
This system allows you to upload course data with student registrations and send personalized WhatsApp/Email messages to students who have paid for courses.

## Excel File Format

Your Excel file must contain **two sheets**:

### Sheet 1: Courses
| Column Name | Description | Example |
|------------|-------------|---------|
| Course Name | Name of the course | Meditation Course |
| Status | Course status | active/draft |
| Duration | Course duration | 2 weeks |
| Price | Course price | 2000 |
| Instructor | Instructor name | Mahesh Bhaiya |

### Sheet 2: Registrations
| Column Name | Description | Example |
|------------|-------------|---------|
| Attendes | Student name | Asim |
| Mobile Number | Student's mobile | 9308766495 |
| Course Fee | Fee paid | 3000 |
| Status | Payment status | Paid/Not Paid |
| Course Name | Course registered for | Meditation Course |
| Teacher | Teacher name | Mahesh Bhaiya |

## How to Use

### Step 1: Upload Course Data
1. Navigate to **"Upload Course Data"** in the menu
2. Click on **"Choose File"** and select your Excel file
3. Click **"Upload Excel File"**
4. Wait for confirmation that the data has been uploaded successfully

### Step 2: View Registrations
1. Navigate to **"Registrations & Messaging"** in the menu
2. Select a course from the dropdown menu
3. View the list of registered students with their payment status

### Step 3: Customize Message Template
1. Edit the message template in the text area
2. Use these variables in your template:
   - `{name}` - Student's name
   - `{course}` - Course name
   - `{teacher}` - Teacher's name

**Example Template:**
```
Dear {name}, Welcome to {course}! Your instructor {teacher} is excited to have you. See you in class!
```

**Output for a student named "Asim":**
```
Dear Asim, Welcome to Meditation Course! Your instructor Mahesh Bhaiya is excited to have you. See you in class!
```

### Step 4: Send Messages
1. Check/uncheck **"Send only to students who have paid"** option
   - ✅ Checked: Messages sent only to students with "Paid" status
   - ❌ Unchecked: Messages sent to all registered students

2. Click **"Send Messages"** button
3. View the message preview to confirm recipients and message content

## Features

### Payment Filter
- **Paid Students Only**: Automatically filters to send messages only to students who have completed payment
- **All Students**: Send messages to all registered students regardless of payment status

### Message Templates
- Fully customizable message templates
- Support for dynamic variables
- Preview messages before sending
- See exactly what each student will receive

### Dashboard Statistics
- Total registrations per course
- Count of paid students
- Count of unpaid students
- Visual status indicators

## API Endpoints (For Developers)

### Upload Course Data
```
POST /upload-course-excel
- Upload Excel file with courses and registrations
```

### Get Registrations
```
GET /registrations/{course_name}
- Get all registrations for a specific course
```

### Send Messages
```
POST /send-messages
Body: {
  "course_name": "Meditation Course",
  "template": "Dear {name}...",
  "send_to_paid_only": true
}
```

## Notes

- Messages are currently **simulated** (not actually sent)
- In production, integrate with WhatsApp Business API or Email service
- Data is stored in-memory (upload fresh data each session)
- For production use, implement a proper database

## Future Enhancements

1. **Actual Message Sending**
   - WhatsApp Business API integration
   - Email service integration (SendGrid, AWS SES, etc.)

2. **Database Storage**
   - PostgreSQL/MySQL for persistent data
   - Student history tracking
   - Message delivery reports

3. **Scheduling**
   - Schedule messages for future dates
   - Automated reminder messages
   - Recurring notifications

4. **Advanced Filtering**
   - Send to specific students
   - Filter by date range
   - Custom criteria

5. **Message Templates Library**
   - Save commonly used templates
   - Template categories (welcome, reminder, completion, etc.)
   - Multi-language support
