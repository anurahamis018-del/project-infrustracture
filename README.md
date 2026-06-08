# Infrastructure & Connectivity Management Module

Full-stack module for managing Wi-Fi credentials, institutional subscriptions, secure file transfers, and complaints/feedback for the Broadcast Media Institution Management System.

## Tech Stack

- **Backend**: Django 6.0 with Django REST Framework
- **Frontend**: React 18 with Vite
- **Database**: PostgreSQL
- **Task Queue**: Celery with Redis
- **File Storage**: S3/MinIO (configurable)
- **Styling**: Tailwind CSS

## Features

### Backend Features
- **WiFi Access Management**: Create, list, and delete Wi-Fi credentials with auto-expiry
- **Subscription Management**: Track institutional subscriptions with renewal reminders
- **File Transfer**: Secure file sharing with signed URLs and auto-deletion
- **Complaint System**: Submit and manage complaints with status tracking
- **Email Notifications**: Automated emails for subscription renewals and complaint responses
- **Background Tasks**: Celery tasks for cleanup and reminders

### Frontend Features
- **WiFi Page**: View active SSIDs with expiry countdown
- **Subscription Page**: Manage subscriptions with renewal status indicators
- **File Transfer Page**: Drag-and-drop file upload with receiver selection
- **My Files Page**: Track sent/received files with download links
- **Complaints Page**: Submit and view personal complaints
- **Admin Complaints Page**: Manage all complaints with filtering and response editing
- **Status Badges**: Color-coded status indicators (Active, Expired, Pending, Resolved, Escalated)
- **Pagination**: 20 items per page across all list views
- **UTC/Local Time**: All timestamps stored in UTC, displayed in local time

## Setup Instructions

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Configure environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

5. Run migrations:
```bash
python manage.py makemigrations
python manage.py migrate
```

6. Create a superuser:
```bash
python manage.py createsuperuser
```

7. Start the development server:
```bash
python manage.py runserver
```

8. Start Celery worker (in a separate terminal):
```bash
celery -A config worker -l info
```

9. Start Celery beat for scheduled tasks (in another terminal):
```bash
celery -A config beat -l info
```

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:
```bash
cp .env.example .env
# Edit .env if needed (default: VITE_API_URL=http://localhost:8000)
```

4. Start the development server:
```bash
npm run dev
```

## API Endpoints

### WiFi
- `GET /api/v1/infra/wifi/` - List all active WiFi credentials
- `POST /api/v1/infra/wifi/` - Create new WiFi credential (Admin only)
- `DELETE /api/v1/infra/wifi/{id}/` - Delete WiFi credential (Admin only)

### Subscriptions
- `GET /api/v1/infra/subscriptions/` - List all subscriptions
- `POST /api/v1/infra/subscriptions/` - Create new subscription (Admin only)
- `PATCH /api/v1/infra/subscriptions/{id}/` - Update subscription (Admin only)
- `DELETE /api/v1/infra/subscriptions/{id}/` - Delete subscription (Admin only)
- `GET /api/v1/infra/subscriptions/expiring_soon/` - Get subscriptions expiring in 7 days

### File Transfer
- `POST /api/v1/infra/files/` - Upload and send a file
- `GET /api/v1/infra/files/` - List files (sent/received by current user)
- `GET /api/v1/infra/files/{id}/download/` - Get signed download URL
- `DELETE /api/v1/infra/files/{id}/` - Delete file

### Complaints
- `POST /api/v1/infra/complaints/` - Submit a new complaint
- `GET /api/v1/infra/complaints/` - List complaints (filter by status)
- `PATCH /api/v1/infra/complaints/{id}/` - Update complaint status and response

### Users
- `GET /api/v1/infra/users/` - List all users

## Environment Variables

### Backend (.env)
```
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# Database
DB_NAME=infrastructure_db
DB_USER=postgres
DB_PASSWORD=password
DB_HOST=localhost
DB_PORT=5432

# Email Configuration
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
DEFAULT_FROM_EMAIL=noreply@broadcastmedia.com

# Celery Configuration
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0

# S3/MinIO Configuration
USE_S3=False
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_STORAGE_BUCKET_NAME=infrastructure-files
AWS_S3_ENDPOINT_URL=http://localhost:9000
AWS_S3_REGION_NAME=us-east-1
```

### Frontend (.env)
```
VITE_API_URL=http://localhost:8000
```

## Business Logic

### WiFi Credentials
- Auto-expire after `expiry_date`
- Only active credentials are shown in list view
- Passwords are hidden in list view for security

### Subscriptions
- Daily background task checks for subscriptions expiring in ≤7 days
- Email reminders sent automatically
- Renewal countdown displayed with color coding:
  - Green: >7 days remaining
  - Amber: ≤7 days remaining
  - Red: Expired

### File Transfer
- Files stored in S3/MinIO or local filesystem
- Signed download URLs valid for 24 hours
- Auto-deletion after expiry date
- Download count tracked

### Complaints
- Email notifications sent to admin/IT on new submission
- Status changes logged
- Email sent to user when complaint is resolved
- Categories: WiFi, Subscription, File, Other
- Status: Open, In Progress, Resolved, Escalated

## Production Deployment

1. Set `DEBUG=False` in backend `.env`
2. Configure proper `ALLOWED_HOSTS`
3. Use production database (PostgreSQL)
4. Set up Redis for Celery
5. Configure S3/MinIO for file storage
6. Use production email server
7. Build frontend: `npm run build`
8. Serve frontend with nginx or similar
9. Use Gunicorn/uWSGI for Django
10. Set up supervisor/systemd for process management

## License

Proprietary - Broadcast Media Institution Management System
