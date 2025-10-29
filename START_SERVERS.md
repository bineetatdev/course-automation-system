# How to Start the Application

## Prerequisites
- Python 3.x installed
- Node.js and npm installed

## Starting the Backend (FastAPI)

Open a terminal and run:

```bash
cd backend
source venv/bin/activate  # On Windows: venv\Scripts\activate
uvicorn main:app --reload --port 8000
```

The backend will be available at: `http://localhost:8000`

## Starting the Frontend (React)

Open another terminal and run:

```bash
cd frontend
npm start
```

The frontend will automatically open at: `http://localhost:3000`

## Quick Test

1. Backend should be running at `http://localhost:8000`
2. Visit `http://localhost:8000/docs` to see the API documentation
3. Frontend should be running at `http://localhost:3000`

## Using the Messaging Feature

1. Go to **"Upload Course Data"** tab
2. Upload the `sample-courses.xlsx` file from the frontend folder
3. Go to **"Registrations & Messaging"** tab
4. Select "Meditation Course" from the dropdown
5. Edit the message template if needed
6. Check the "Send only to students who have paid" option
7. Click "Send Messages"
8. View the message preview to see what was sent

## Default Message Template

```
Dear {name}, Welcome to {course}! Your instructor {teacher} is excited to have you. See you in class!
```

## Troubleshooting

### Backend won't start
- Make sure virtual environment is activated
- Check if port 8000 is available
- Verify all dependencies are installed: `pip install -r requirements.txt`

### Frontend won't start
- Make sure dependencies are installed: `npm install`
- Check if port 3000 is available
- Clear node_modules and reinstall if needed

### CORS errors
- Ensure backend is running on port 8000
- Check CORS settings in backend/main.py
