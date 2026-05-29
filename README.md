# Visa Automation (n8n)

End-to-end WhatsApp visa application automation built on n8n. Users submit visa requests and documents via WhatsApp (Twilio), the workflow manages application state in Google Sheets, parses uploaded documents with LlamaIndex, analyzes them with an LLM (Groq), and sends automated status updates back over WhatsApp.

## Main Workflow

`workflows\visa-automation-agent.json` — complete end-to-end workflow.

---

# Features

* WhatsApp-based visa application workflow
* Automated user onboarding
* Stateful application tracking
* Passport/document upload handling
* AI-powered document parsing with LlamaIndex
* LLM-based information extraction using Groq
* Google Sheets as lightweight database
* Automated visa status notifications
* Duplicate-notification prevention using notification flags
* Human-in-the-loop workflow support

---

# Architecture Overview

```text
WhatsApp User
      ↓
 Twilio Webhook
      ↓
 User Lookup
      ↓
 State Routing
      ↓
 Document Processing
      ↓
 LlamaIndex Parsing
      ↓
 Groq Analysis
      ↓
 Google Sheets
      ↓
 Status Updates
      ↓
 WhatsApp Notifications
```

---

# How It Works

## 1. Inbound WhatsApp Message

A Twilio webhook receives the user's message and normalizes the payload:

* Phone number
* User name
* Message body
* Media URL

---

## 2. User Lookup

The workflow searches the Users sheet using:

* Name
* Phone Number

If the user does not exist:

* Creates a new record
* Sets state to `AWAITING_DOCUMENTS`
* Sends onboarding message

If the user already exists:

* Routes based on current application state

---

## 3. State Management

The workflow uses a state-machine approach.

Supported states:

| State                 | Description                            |
| --------------------- | -------------------------------------- |
| AWAITING_DOCUMENTS    | Waiting for passport/travel document   |
| DOCUMENTS_PROCESSING  | Documents uploaded and being processed |
| PAYMENT_PENDING       | Awaiting payment confirmation          |
| VISA_STATUS_AVAILABLE | Visa status available                  |

A Switch node routes users based on their current state.

---

## 4. Document Submission

When a user uploads a document:

### Step 1

Document is downloaded from Twilio Media URL.

### Step 2

Uploaded to LlamaIndex Cloud Parser.

### Step 3

Workflow waits and polls until:

```text
status = SUCCESS
```

### Step 4

Parsed markdown is retrieved.

### Step 5

Groq LLM extracts passport information.

### Step 6

Extracted information is stored in the Cases sheet.

---

## 5. Case Creation

Each application creates a record in the Cases sheet:

| Column            |
| ----------------- |
| Number            |
| passport_number   |
| payment_status    |
| notification_sent |

Default values:

```text
payment_status = pending
notification_sent = FALSE
```

---

## 6. Payment Processing

Visa officers update:

```text
payment_status
```

inside the Cases sheet.

Supported example values:

```text
pending
Done
```

---

## 7. Automated Visa Status Notifications

A Google Sheets Trigger monitors:

```text
payment_status
```

changes.

When:

```text
payment_status == Done
```

the workflow automatically sends a WhatsApp notification to the applicant.

---

## 8. Duplicate Notification Prevention

To prevent applicants from receiving duplicate visa-status notifications, a notification control mechanism was implemented.

### Logic

Notification is sent only when:

```text
payment_status == Done
AND
notification_sent != TRUE
```

After sending the notification:

```text
notification_sent = TRUE
```

is written back to the Cases sheet.

### Benefits

Prevents duplicate messages when:

```text
Done → Pending → Done
```

or when rows are edited after notification delivery.

This makes notification delivery idempotent and improves workflow reliability.

---

# Nodes Overview

| Node                   | Purpose                                          |
| ---------------------- | ------------------------------------------------ |
| Webhook                | Receives inbound Twilio WhatsApp messages        |
| Code in JavaScript     | Normalizes Twilio payload                        |
| Google Sheets (Get)    | Finds existing users                             |
| If / Switch            | Routes by state and workflow conditions          |
| Google Sheets (Append) | Creates users and cases                          |
| Google Sheets (Update) | Updates user states and notification flags       |
| Twilio                 | Sends WhatsApp messages                          |
| HTTP Request           | Downloads media and communicates with LlamaIndex |
| Wait                   | Polling delay for parser completion              |
| Basic LLM Chain        | Extracts information from parsed documents       |
| Groq Chat Model        | LLM processing                                   |
| Google Sheets Trigger  | Monitors payment status updates                  |
| Notification Update    | Marks notifications as sent                      |

---

# Google Sheets Structure

## Users Sheet

| Column    |
| --------- |
| name      |
| number    |
| state     |
| media_url |

---

## Cases Sheet

| Column            |
| ----------------- |
| Number            |
| passport_number   |
| payment_status    |
| notification_sent |

---

# Run n8n Locally

```bash
docker run -it --rm \
--name n8n \
-p 5678:5678 \
-v n8n_data:/home/node/.n8n \
docker.n8n.io/n8nio/n8n
```

Open:

```text
http://localhost:5678
```

---

# Import Workflow

Inside n8n:

```text
Workflows → Import from File
```

Select:

```text
workflows/final-visa-automation.json
```

---

# Required Credentials

Create the following credentials inside n8n:

## Google Sheets OAuth2

Used for:

* User database
* Case database
* Status updates

## Twilio

Used for:

* WhatsApp messaging
* Media downloads

## Groq API

Used for:

* Passport information extraction

## LlamaIndex Cloud

Used for:

* Document parsing
* OCR processing

---

# Google OAuth Setup (n8n + ngrok)

## Set Public URL

```env
N8N_EDITOR_BASE_URL=https://<your-ngrok-domain>
WEBHOOK_URL=https://<your-ngrok-domain>/
```

---

## Authorized Redirect URI

Add to Google Cloud:

```text
https://<your-ngrok-domain>/rest/oauth2-credential/callback
```

---

# Security Notes

* Do not commit API keys.
* Do not commit OAuth client secrets.
* Use placeholders in exported workflows.
* Rotate credentials immediately if accidentally exposed.
* Store credentials using n8n Credential Manager.

---

# Future Improvements

* PostgreSQL instead of Google Sheets
* Multi-document support
* Email notifications
* Admin dashboard
* Payment gateway integration
* Error handling for failed parsing jobs
* Audit logging and analytics

---

# Tech Stack

* n8n
* Twilio WhatsApp API
* Google Sheets API
* LlamaIndex Cloud Parser
* Groq LLM
* JavaScript
* Docker

---

# Key Engineering Decisions

* State-machine workflow architecture
* Event-driven automation using Google Sheets triggers
* AI-powered document extraction pipeline
* Idempotent notification delivery using `notification_sent`
* Separation of user state and case state
* Human-in-the-loop payment approval workflow
