# Resume Email Automation System

A Spring Boot application to automate sending your resume to multiple HR contacts from a PDF list.

## Features

- ✅ Extract HR contacts from PDF tables
- ✅ PostgreSQL database for tracking
- ✅ Personalized email templates
- ✅ Rate limiting to avoid spam flags
- ✅ Batch processing with delays
- ✅ Duplicate email detection
- ✅ Async email sending
- ✅ Real-time statistics and progress tracking

## Prerequisites

- Java 17 or higher
- Maven 3.6+
- PostgreSQL 12+
- Gmail account with App Password enabled

## Setup Instructions

### 1. Database Setup

Create PostgreSQL database:

```sql
CREATE DATABASE resume_automation;
```

### 2. Gmail App Password Setup

1. Go to Google Account Settings → Security
2. Enable 2-Step Verification
3. Go to App Passwords
4. Generate password for "Mail" app
5. Copy the 16-character password

### 3. Configure Application

Edit `src/main/resources/application.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/resume_automation
    username: your_postgres_username
    password: your_postgres_password
  
  mail:
    username: your-email@gmail.com
    password: your-16-char-app-password

app:
  email:
    from: your-email@gmail.com
    from-name: Your Full Name
```

### 4. Build and Run

```bash
# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## API Endpoints

### 1. Upload HR List PDF

```bash
POST /api/v1/automation/upload-hr-list
Content-Type: multipart/form-data

# Example using curl
curl -X POST http://localhost:8080/api/v1/automation/upload-hr-list \
  -F "file=@/path/to/hr-list.pdf"
```

**Response:**
```json
{
  "message": "HR list processed successfully",
  "contactsAdded": 1850,
  "duplicatesSkipped": 150
}
```

### 2. Upload Your Resume

```bash
POST /api/v1/automation/upload-resume
Content-Type: multipart/form-data

# Example
curl -X POST http://localhost:8080/api/v1/automation/upload-resume \
  -F "file=@/path/to/your-resume.pdf"
```

### 3. Get Default Email Template

```bash
GET /api/v1/automation/email-template

# Example
curl http://localhost:8080/api/v1/automation/email-template
```

**Response:**
```json
{
  "subject": "Application for Software Developer Position - Spring Boot Specialist",
  "body": "Dear {name},\n\nI hope this email finds you well..."
}
```

### 4. Send Emails (Start Automation)

```bash
POST /api/v1/automation/send-emails
Content-Type: application/json

# With custom template
curl -X POST http://localhost:8080/api/v1/automation/send-emails \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "Application for Backend Developer - Spring Boot Expert",
    "body": "Dear {name},\n\nI am reaching out regarding opportunities at {company}...\n\nBest regards"
  }'

# Or use defaults (empty body)
curl -X POST http://localhost:8080/api/v1/automation/send-emails
```

**Response:**
```json
{
  "message": "Email sending started in background. Check /statistics for progress."
}
```

### 5. Check Statistics

```bash
GET /api/v1/automation/statistics

# Example
curl http://localhost:8080/api/v1/automation/statistics
```

**Response:**
```json
{
  "totalContacts": 2000,
  "pending": 500,
  "sent": 1450,
  "failed": 45,
  "skipped": 5
}
```

### 6. View All Contacts

```bash
GET /api/v1/automation/contacts

curl http://localhost:8080/api/v1/automation/contacts
```

### 7. Reset All to Pending

```bash
POST /api/v1/automation/reset

curl -X POST http://localhost:8080/api/v1/automation/reset
```

### 8. Delete All Contacts

```bash
DELETE /api/v1/automation/contacts

curl -X DELETE http://localhost:8080/api/v1/automation/contacts
```

## PDF Format Requirements

Your HR list PDF should have a table format like:

| HR Name | Email | Company (Optional) |
|---------|-------|-------------------|
| John Doe | john@company.com | Tech Corp |
| Jane Smith | jane@startup.io | Startup Inc |

- First row is treated as header (skipped)
- Minimum 2 columns: Name and Email
- Third column (Company) is optional
- Email validation is automatic

## Email Template Personalization

You can use these placeholders in subject and body:

- `{name}` - HR person's name
- `{email}` - HR person's email
- `{company}` - Company name (if provided in PDF)

**Example:**

```
Subject: Application for Position at {company} - Spring Boot Developer

Dear {name},

I am writing to express interest in opportunities at {company}...
```

## Rate Limiting & Safety

The application includes smart rate limiting:

- **2 seconds delay** between each email (configurable)
- **Batch processing**: After every 50 emails, 10-second pause
- **Duplicate prevention**: Same email won't be added twice
- **Async processing**: Won't block your API

### Adjusting Rate Limits

Edit `application.yml`:

```yaml
app:
  email:
    delay-between-emails: 3000  # 3 seconds
    batch-size: 30  # pause after 30 emails
    batch-pause: 15000  # 15 seconds pause
```

## Troubleshooting

### 1. Gmail Authentication Failed

**Error:** `AuthenticationFailedException`

**Solution:**
- Ensure 2-Step Verification is enabled
- Use App Password, not regular password
- Check username/password in `application.yml`

### 2. PDF Parsing Issues

**Error:** `Failed to parse PDF`

**Solution:**
- Ensure PDF has clear table structure
- Check if text is selectable (not scanned image)
- First row should be header

### 3. Email Sending Too Fast

**Solution:**
- Increase `delay-between-emails` in config
- Reduce `batch-size`
- Gmail has daily limits (~500 emails/day for free accounts)

### 4. Database Connection Error

**Solution:**
```bash
# Check PostgreSQL is running
sudo systemctl status postgresql

# Verify database exists
psql -U postgres -c "\l"
```

## Database Schema

```sql
CREATE TABLE hr_contacts (
    id BIGSERIAL PRIMARY KEY,
    hr_name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    company VARCHAR(255),
    status VARCHAR(20) NOT NULL,
    error_message TEXT,
    sent_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

## Testing with Postman

Import this collection:

1. Create new collection "Resume Automation"
2. Add requests as shown in API Endpoints section
3. Set base URL: `http://localhost:8080/api/v1/automation`

## Production Deployment Tips

1. **Use professional email service** (SendGrid, AWS SES) instead of Gmail
2. **Add authentication** (Spring Security with JWT)
3. **Implement job queue** (Redis, RabbitMQ) for better scalability
4. **Add frontend** (React/Angular) for easier management
5. **Set up monitoring** (Prometheus, Grafana)
6. **Use environment variables** for sensitive data

## Important Notes

⚠️ **Gmail Limits:**
- Free Gmail: ~500 emails/day
- Google Workspace: ~2000 emails/day

⚠️ **Best Practices:**
- Don't send all 2000 emails at once
- Spread over multiple days
- Monitor spam complaints
- Keep professional email content

⚠️ **Legal Compliance:**
- Include unsubscribe option
- Follow GDPR/CAN-SPAM regulations
- Only email publicly listed contacts

## Example Complete Workflow

```bash
# 1. Start application
mvn spring-boot:run

# 2. Upload HR list PDF
curl -X POST http://localhost:8080/api/v1/automation/upload-hr-list \
  -F "file=@hr-contacts.pdf"

# 3. Upload your resume
curl -X POST http://localhost:8080/api/v1/automation/upload-resume \
  -F "file=@my-resume.pdf"

# 4. Check statistics
curl http://localhost:8080/api/v1/automation/statistics

# 5. Start sending (will run in background)
curl -X POST http://localhost:8080/api/v1/automation/send-emails \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "Application - Spring Boot Developer",
    "body": "Dear {name},\n\nI am interested in opportunities at {company}...\n\nRegards,\nYour Name"
  }'

# 6. Monitor progress
curl http://localhost:8080/api/v1/automation/statistics
```

## Support

For issues or questions:
- Check logs in `logs/` directory
- Review application.yml configuration
- Verify database connectivity
- Test with small batch first (10-20 emails)

## License

MIT License - Feel free to modify and use!

---

**Happy Job Hunting! 🚀**
