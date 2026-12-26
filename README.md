# Smart Lead Management System

An automated lead management system built using n8n to simplify customer enquiry handling, lead qualification and sales communication.

## 🚀 Features

- Automated customer enquiry collection
- Customer data validation
- Lead classification and scoring
- Google Sheets integration
- Automated customer acknowledgement
- Sales team notifications
- High-priority lead alerts
- Invalid lead management
- Automated error handling

## 🛠️ Tech Stack

- n8n
- Docker
- Google Sheets API
- Gmail API
- JavaScript
- HTML
- Webhooks


## ⚙️ Workflow Architecture

![Workflow](./Screenshot/main%20workflow.png)


## 📊 Lead Classification

| Lead Type | Budget | Priority | Score |
|---|---|---|---|
| Hot | ₹50,000 and above | High | 100 |
| Warm | ₹20,000 to below ₹50,000 | Medium | 60 |
| Cold | Below ₹20,000 | Low | 30 |

## 🔄 How It Works

1. Customer submits an enquiry.
2. Customer information is validated.
3. Leads are classified based on budget.
4. Lead details are stored in Google Sheets.
5. Automated emails are sent to customers and sales teams.
6. High-priority leads trigger additional alerts.
7. Unexpected workflow failures trigger admin notifications.

## 📁 Project Structure

    n8n-smart-lead-management/
    ├── workflows/
    │   ├── lead_management.json
    │   └── error_handler.json
    ├── screenshots/
    └── README.md

## 💼 Business Benefits

- Reduces manual work
- Improves customer response time
- Simplifies lead prioritization
- Streamlines sales operations
- Enables automated failure monitoring

## 🔮 Future Enhancements

- AI-powered lead scoring
- Automated customer follow-ups
- CRM integration
- Sales analytics dashboard
