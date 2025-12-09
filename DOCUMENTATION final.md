# Trax Omni CRM - Comprehensive Technical Documentation

**Version:** 1.0.0  
**Last Updated:** December 7, 2024  
**Status:** Production Ready

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Project Structure](#2-project-structure)
3. [Backend API Reference](#3-backend-api-reference)
4. [Database Schema](#4-database-schema)
5. [Mobile App Architecture](#5-mobile-app-architecture)
6. [Environment Variables & Secrets](#6-environment-variables--secrets)
7. [Integrations](#7-integrations)
8. [Setup Instructions](#8-setup-instructions)
9. [Deployment](#9-deployment)
10. [Features Overview](#10-features-overview)

---

## 1. Project Overview

Trax Omni is a comprehensive CRM (Customer Relationship Management) mobile application designed to compete with existing CRM solutions like Jaldi in Pakistan and expand worldwide.

### Tech Stack

| Component | Technology |
|-----------|------------|
| Mobile App | React Native with Expo SDK 49 |
| Backend | Node.js with Express.js |
| Database | PostgreSQL (Neon-backed on Replit) |
| Authentication | JWT (JSON Web Tokens) |
| Email Service | Brevo (formerly Sendinblue) |
| State Management | React Context API |
| Navigation | React Navigation v6 |

### Key Features

- User Authentication (Email/OTP, Google OAuth)
- Leads Management with Lead Scoring
- Contacts Management
- Pipeline View (Kanban-style)
- Team Management & Activity Tracking
- Voice Notes for Leads/Contacts
- Call Logging with Click-to-Call
- Follow-up Reminders
- Facebook/Instagram Lead Import
- Advanced Analytics Dashboard
- Offline Mode with Auto-Sync
- Business Card Scanner
- WhatsApp Integration
- Subscription Plans Management

---

## 2. Project Structure

### Root Directory

```
/
├── backend/                    # Backend Express.js API
├── trax-omni-mobile/          # React Native mobile app
├── replit.md                   # Project overview and notes
└── DOCUMENTATION.md           # This file
```

### Backend Structure

```
backend/
├── package.json                # Backend dependencies
├── src/
│   ├── index.js               # Main server entry point (port 5000)
│   ├── config/
│   │   ├── database.js        # PostgreSQL connection pool
│   │   └── jwt.js             # JWT configuration
│   ├── middleware/
│   │   └── auth.js            # JWT authentication middleware
│   ├── models/
│   │   └── schema.js          # Database tables initialization
│   ├── routes/
│   │   ├── auth.js            # Authentication endpoints
│   │   ├── leads.js           # Leads CRUD + scoring
│   │   ├── contacts.js        # Contacts CRUD
│   │   ├── organizations.js   # Organization & team management
│   │   ├── pipeline.js        # Pipeline stages
│   │   ├── subscriptions.js   # Subscription plans
│   │   ├── integrations.js    # Third-party integrations
│   │   ├── industries.js      # Industry list
│   │   ├── dashboard.js       # Dashboard stats
│   │   ├── reminders.js       # Follow-up reminders
│   │   ├── call-logs.js       # Call logging
│   │   ├── voice-notes.js     # Voice notes CRUD
│   │   ├── team-activity.js   # Team activity tracking
│   │   ├── analytics.js       # Analytics & reporting
│   │   └── facebook-leads.js  # Facebook/Instagram lead import
│   ├── services/
│   │   ├── email.js           # Brevo email service
│   │   └── leadScoring.js     # Lead scoring algorithms
│   └── utils/
│       └── helpers.js         # Utility functions
```

### Mobile App Structure

```
trax-omni-mobile/
├── App.js                      # Main entry point
├── app.json                    # Expo configuration
├── eas.json                    # EAS Build configuration
├── package.json                # Dependencies
├── babel.config.js             # Babel configuration
├── assets/                     # App icons and splash screens
└── src/
    ├── components/             # Reusable UI components
    │   ├── AddReminderModal.js
    │   ├── CallLogModal.js
    │   ├── EmptyState.js
    │   ├── ErrorMessage.js
    │   ├── NetworkBanner.js
    │   ├── SyncStatusBar.js
    │   ├── VoiceNoteRecorder.js
    │   └── VoiceNotesList.js
    ├── config/
    │   └── index.js            # Environment configuration
    ├── context/
    │   ├── AuthContext.js      # Authentication state
    │   ├── OfflineContext.js   # Offline mode & sync state
    │   └── ThemeContext.js     # Theme/dark mode
    ├── hooks/
    │   └── useNetworkStatus.js # Network connectivity hook
    ├── navigation/
    │   ├── AuthNavigator.js    # Login/Register navigation
    │   ├── MainNavigator.js    # Main app tabs
    │   └── RootNavigator.js    # Root navigation
    ├── screens/                # All app screens (26 total)
    │   ├── AddContactScreen.js
    │   ├── AddLeadScreen.js
    │   ├── AnalyticsScreen.js
    │   ├── BillingHistoryScreen.js
    │   ├── BusinessCardScannerScreen.js
    │   ├── ContactDetailScreen.js
    │   ├── ContactsScreen.js
    │   ├── DashboardScreen.js
    │   ├── FacebookIntegrationScreen.js
    │   ├── IntegrationsScreen.js
    │   ├── LeadDetailScreen.js
    │   ├── LeadsScreen.js
    │   ├── LoadingScreen.js
    │   ├── LoginScreen.js
    │   ├── NotificationsScreen.js
    │   ├── OrganizationScreen.js
    │   ├── OTPVerificationScreen.js
    │   ├── PipelineScreen.js
    │   ├── PlansScreen.js
    │   ├── ProfileScreen.js
    │   ├── RegisterScreen.js
    │   ├── RemindersScreen.js
    │   ├── SettingsScreen.js
    │   ├── SocialLeadsScreen.js
    │   ├── TeamActivityScreen.js
    │   └── TeamMembersScreen.js
    ├── services/
    │   ├── api.js              # API service with all endpoints
    │   ├── notifications.js    # Push notification service
    │   └── offlineSync.js      # Offline sync service
    └── utils/
        └── storage.js          # AsyncStorage utilities
```

---

## 3. Backend API Reference

### Base URL
- **Development:** `http://localhost:5000/api`
- **Production:** `https://trax-omni-mobile-1-zip--3ddigitalmediaa.replit.app/api`

### Authentication Headers
All protected endpoints require:
```
Authorization: Bearer <jwt_token>
X-Organization-Id: <organization_uuid>
```

### Response Format
API responses use different structures depending on the endpoint:

**Standard Envelope** (used by most endpoints via `formatResponse()` helper):
- Auth, Leads, Contacts, Dashboard, Analytics, Team Activity, Pipeline, Organizations, Subscriptions, Facebook Leads, Voice Notes, Call Logs, Integrations
```json
{
  "success": true,
  "message": "Success",
  "data": { ... }
}
```

**Raw Object/Array Responses** (no envelope):
- Reminders only: `{ "reminders": [...] }` for GET lists, raw object for POST/PUT, `{ "message": "..." }` for DELETE

**Error Responses** (varies by endpoint):
```json
{ "success": false, "message": "Error description" }
```
or
```json
{ "error": "Error description" }
```
or
```json
{ "message": "Error description" }
```

> **Note:** Refer to each endpoint section below for the exact response shape.

---

### 3.1 Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/auth/register/send-otp` | Send OTP to email | No |
| POST | `/auth/register/resend-otp` | Resend OTP | No |
| POST | `/auth/register/verify-otp` | Verify OTP code | No |
| POST | `/auth/register` | Complete registration | No |
| POST | `/auth/login` | User login | No |
| POST | `/auth/google` | Google OAuth login | No |
| GET | `/auth/me` | Get current user | Yes |

#### POST `/auth/register/send-otp`
**Request Body:**
```json
{
  "email": "user@example.com",
  "phone": "3001234567",
  "countryCode": "+92"
}
```
**Response:**
```json
{
  "success": true,
  "data": { "email": "user@example.com" },
  "message": "Verification code sent to your email"
}
```

#### POST `/auth/register`
**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "3001234567",
  "countryCode": "+92",
  "organizationName": "My Company",
  "industry": "Technology",
  "otp": "123456"
}
```
**Response:**
```json
{
  "success": true,
  "data": {
    "token": "jwt_token_here",
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe"
    },
    "organization": {
      "id": "uuid",
      "name": "My Company",
      "industry": "Technology"
    }
  }
}
```

#### POST `/auth/login`
**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

---

### 3.2 Leads Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/leads` | List leads with pagination |
| GET | `/leads/:id` | Get lead details |
| POST | `/leads` | Create new lead |
| PUT | `/leads/:id` | Update lead |
| DELETE | `/leads/:id` | Delete lead |
| GET | `/leads/stats` | Get lead statistics |
| GET | `/leads/score-summary` | Get score distribution |
| POST | `/leads/:id/recalculate-score` | Recalculate lead score |
| POST | `/leads/recalculate-all-scores` | Recalculate all scores |

#### GET `/leads`
**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| page | number | Page number (default: 1) |
| limit | number | Items per page (default: 20) |
| search | string | Search in title, contact name, email |
| status | string | Filter by status |
| stage_id | uuid | Filter by pipeline stage |
| assigned_to | uuid | Filter by assigned user |
| score_category | string | Filter by score (hot/warm/cold) |
| sort_by | string | Sort by score/value/created_at |

#### POST `/leads`
**Request Body:**
```json
{
  "title": "Lead Title",
  "value": 5000,
  "stageId": "uuid",
  "status": "new",
  "source": "Website",
  "priority": "high",
  "contactName": "Jane Smith",
  "contactEmail": "jane@example.com",
  "contactPhone": "+923001234567",
  "company": "ACME Corp",
  "notes": "Interested in enterprise plan",
  "expectedCloseDate": "2024-12-31",
  "assignedTo": "uuid"
}
```

---

### 3.3 Contacts Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/contacts` | List contacts with pagination |
| GET | `/contacts/:id` | Get contact details |
| POST | `/contacts` | Create new contact |
| PUT | `/contacts/:id` | Update contact |
| DELETE | `/contacts/:id` | Delete contact |

#### POST `/contacts`
**Request Body:**
```json
{
  "firstName": "Jane",
  "lastName": "Smith",
  "email": "jane@example.com",
  "phone": "+923001234567",
  "company": "ACME Corp",
  "jobTitle": "CEO",
  "address": "123 Business Street",
  "notes": "VIP client",
  "type": "customer"
}
```

---

### 3.4 Pipeline Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/pipeline/stages` | Get pipeline stages |
| GET | `/pipeline/leads` | Get leads grouped by stage |

---

### 3.5 Organizations Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/organizations/current` | Get current organization |
| PUT | `/organizations/current` | Update organization |
| GET | `/organizations/members` | List team members |
| POST | `/organizations/members/invite` | Invite team member |
| DELETE | `/organizations/members/:id` | Remove team member |
| PATCH | `/organizations/members/:id/role` | Update member role |
| GET | `/organizations/my-role` | Get current user's role |

---

### 3.6 Reminders Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/reminders` | List reminders |
| GET | `/reminders/today` | Get today's reminders |
| POST | `/reminders` | Create reminder |
| PUT | `/reminders/:id` | Update reminder |
| DELETE | `/reminders/:id` | Delete reminder |

#### GET `/reminders`
**Response:**
```json
{
  "reminders": [
    {
      "id": "uuid",
      "title": "Follow up call",
      "description": "Call about proposal",
      "reminder_date": "2024-12-08T10:00:00Z",
      "reminder_type": "follow_up",
      "is_completed": false,
      "lead_id": "uuid",
      "contact_id": "uuid",
      "lead_title": "Lead Name",
      "contact_first_name": "John",
      "contact_last_name": "Doe"
    }
  ]
}
```

#### POST `/reminders`
**Request Body:**
```json
{
  "title": "Follow up call",
  "description": "Call about proposal",
  "reminderDate": "2024-12-08T10:00:00Z",
  "reminderType": "follow_up",
  "leadId": "uuid",
  "contactId": "uuid"
}
```
**Response:** Returns the created reminder object directly (not wrapped in envelope).

#### PUT `/reminders/:id`
**Response:** Returns the updated reminder object directly.

#### DELETE `/reminders/:id`
**Response:**
```json
{
  "message": "Reminder deleted successfully"
}
```

---

### 3.7 Call Logs Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/call-logs` | List call logs |
| GET | `/call-logs/recent` | Get recent calls |
| GET | `/call-logs/stats` | Get call statistics |
| POST | `/call-logs` | Create call log |
| PUT | `/call-logs/:id` | Update call log |
| DELETE | `/call-logs/:id` | Delete call log |

#### POST `/call-logs`
**Request Body:**
```json
{
  "leadId": "uuid",
  "contactId": "uuid",
  "phoneNumber": "+923001234567",
  "callType": "outbound",
  "durationSeconds": 180,
  "outcome": "answered",
  "notes": "Discussed pricing",
  "calledAt": "2024-12-07T14:30:00Z"
}
```

---

### 3.8 Voice Notes Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/voice-notes` | List voice notes |
| GET | `/voice-notes/:id` | Get voice note |
| POST | `/voice-notes` | Create voice note |
| PUT | `/voice-notes/:id` | Update voice note |
| DELETE | `/voice-notes/:id` | Delete voice note |

#### POST `/voice-notes`
**Request Body:**
```json
{
  "title": "Meeting notes",
  "audioData": "base64_encoded_audio_data",
  "durationSeconds": 45,
  "fileSize": 128000,
  "mimeType": "audio/m4a",
  "leadId": "uuid",
  "contactId": "uuid",
  "transcription": "Optional transcription text"
}
```

---

### 3.9 Team Activity Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/team-activity` | Get team activities |
| GET | `/team-activity/summary` | Get activity summary |

---

### 3.10 Analytics Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/analytics/overview` | Get overview stats |
| GET | `/analytics/leads-trend` | Get leads trend data |
| GET | `/analytics/revenue-trend` | Get revenue trend data |
| GET | `/analytics/pipeline-breakdown` | Get pipeline breakdown |
| GET | `/analytics/lead-sources` | Get lead sources breakdown |
| GET | `/analytics/team-performance` | Get team performance |
| GET | `/analytics/activity-summary` | Get activity summary |
| GET | `/analytics/score-distribution` | Get lead score distribution |

#### GET `/analytics/overview`
**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| period | number | Number of days (default: 30) |

**Response:**
```json
{
  "data": {
    "totalLeads": 150,
    "periodLeads": 25,
    "leadGrowth": 15,
    "totalContacts": 200,
    "wonDeals": 12,
    "lostDeals": 5,
    "revenue": 75000,
    "conversionRate": 70,
    "totalCalls": 89,
    "totalActivities": 156,
    "period": 30
  }
}
```

---

### 3.11 Facebook/Instagram Leads Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/facebook-leads/webhook` | Meta webhook verification |
| POST | `/facebook-leads/webhook` | Receive lead webhooks |
| GET | `/facebook-leads/leads` | List social leads |
| POST | `/facebook-leads/leads/:id/convert` | Convert to CRM lead |
| DELETE | `/facebook-leads/leads/:id` | Delete social lead |
| GET | `/facebook-leads/stats` | Get social lead stats |
| POST | `/facebook-leads/test-connection` | Test Meta connection |
| GET | `/facebook-leads/forms` | Get lead forms |

---

### 3.12 Subscriptions Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/subscriptions/current` | Get current subscription |
| GET | `/subscriptions/plans` | Get available plans |
| POST | `/subscriptions/upgrade` | Upgrade subscription |
| GET | `/subscriptions/billing-history` | Get billing history |

---

### 3.13 Integrations Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/integrations` | List organization integrations |
| GET | `/integrations/available` | List available integrations |
| POST | `/integrations` | Configure integration |
| PUT | `/integrations/:id/toggle` | Toggle integration active |
| DELETE | `/integrations/:id` | Remove integration |

---

### 3.14 Other Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/dashboard/stats` | Get dashboard statistics |
| GET | `/industries` | Get industries list |
| GET | `/health` | Health check endpoint |

---

## 4. Database Schema

### 4.1 Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  phone VARCHAR(20),
  avatar_url TEXT,
  is_verified BOOLEAN DEFAULT false,
  google_id VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.2 OTPs Table
```sql
CREATE TABLE otps (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) NOT NULL,
  phone VARCHAR(20),
  otp VARCHAR(6) NOT NULL,
  type VARCHAR(20) DEFAULT 'registration',
  verified BOOLEAN DEFAULT false,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.3 Organizations Table
```sql
CREATE TABLE organizations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  industry VARCHAR(100),
  website VARCHAR(255),
  logo_url TEXT,
  address TEXT,
  phone VARCHAR(20),
  email VARCHAR(255),
  owner_id UUID REFERENCES users(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.4 Organization Members Table
```sql
CREATE TABLE organization_members (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  role VARCHAR(50) DEFAULT 'member',
  invited_email VARCHAR(255),
  status VARCHAR(20) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(organization_id, user_id)
);
```

### 4.5 Leads Table
```sql
CREATE TABLE leads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  value DECIMAL(15,2) DEFAULT 0,
  stage_id UUID REFERENCES pipeline_stages(id),
  status VARCHAR(50) DEFAULT 'new',
  source VARCHAR(100),
  priority VARCHAR(20) DEFAULT 'medium',
  assigned_to UUID REFERENCES users(id),
  contact_name VARCHAR(255),
  contact_email VARCHAR(255),
  contact_phone VARCHAR(50),
  company VARCHAR(255),
  notes TEXT,
  expected_close_date DATE,
  lead_score INTEGER DEFAULT 0,
  last_activity_at TIMESTAMP,
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.6 Contacts Table
```sql
CREATE TABLE contacts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100),
  email VARCHAR(255),
  phone VARCHAR(50),
  company VARCHAR(255),
  job_title VARCHAR(100),
  address TEXT,
  notes TEXT,
  type VARCHAR(20) DEFAULT 'lead',
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.7 Pipeline Stages Table
```sql
CREATE TABLE pipeline_stages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL,
  color VARCHAR(20) DEFAULT '#7C3AED',
  position INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
**Default Stages:** New, Contacted, Qualified, Proposal, Negotiation, Won, Lost

### 4.8 Lead Activities Table
```sql
CREATE TABLE lead_activities (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  type VARCHAR(50) NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.9 Subscription Plans Table
```sql
CREATE TABLE subscription_plans (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL,
  price DECIMAL(10,2) NOT NULL,
  billing_period VARCHAR(20) DEFAULT 'monthly',
  features JSONB,
  max_users INTEGER DEFAULT 1,
  max_leads INTEGER DEFAULT 100,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
**Default Plans:**
| Plan | Price | Users | Leads |
|------|-------|-------|-------|
| Trial | $0 | 1 | 50 |
| Starter | $29 | 3 | 500 |
| Professional | $79 | 10 | Unlimited |
| Business | $199 | Unlimited | Unlimited |

### 4.10 Subscriptions Table
```sql
CREATE TABLE subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  plan_id UUID REFERENCES subscription_plans(id),
  status VARCHAR(20) DEFAULT 'active',
  trial_ends_at TIMESTAMP,
  current_period_start TIMESTAMP,
  current_period_end TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.11 Integrations Table
```sql
CREATE TABLE integrations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  type VARCHAR(50) NOT NULL,
  name VARCHAR(100) NOT NULL,
  config JSONB,
  is_active BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.12 Reminders Table
```sql
CREATE TABLE reminders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  contact_id UUID REFERENCES contacts(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  reminder_date TIMESTAMP NOT NULL,
  reminder_type VARCHAR(50) DEFAULT 'follow_up',
  is_completed BOOLEAN DEFAULT false,
  completed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.13 Call Logs Table
```sql
CREATE TABLE call_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  contact_id UUID REFERENCES contacts(id) ON DELETE CASCADE,
  phone_number VARCHAR(50) NOT NULL,
  call_type VARCHAR(20) DEFAULT 'outbound',
  duration_seconds INTEGER DEFAULT 0,
  outcome VARCHAR(50),
  notes TEXT,
  called_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.14 Voice Notes Table
```sql
CREATE TABLE voice_notes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
  contact_id UUID REFERENCES contacts(id) ON DELETE CASCADE,
  title VARCHAR(255),
  audio_data TEXT NOT NULL,
  duration_seconds INTEGER DEFAULT 0,
  file_size INTEGER DEFAULT 0,
  mime_type VARCHAR(50) DEFAULT 'audio/m4a',
  transcription TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.15 Team Activities Table
```sql
CREATE TABLE team_activities (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  action_type VARCHAR(50) NOT NULL,
  entity_type VARCHAR(50) NOT NULL,
  entity_id UUID,
  entity_name VARCHAR(255),
  description TEXT,
  metadata JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_team_activities_org_created 
  ON team_activities(organization_id, created_at DESC);
```

### 4.16 Social Leads Table
```sql
CREATE TABLE social_leads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  platform VARCHAR(50) NOT NULL,
  platform_lead_id VARCHAR(255) NOT NULL,
  page_id VARCHAR(255),
  form_id VARCHAR(255),
  lead_data JSONB,
  status VARCHAR(50) DEFAULT 'pending',
  converted_lead_id UUID REFERENCES leads(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(platform, platform_lead_id)
);

CREATE INDEX idx_social_leads_org_platform 
  ON social_leads(organization_id, platform, created_at DESC);
```

### 4.17 Industries Table
```sql
CREATE TABLE industries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL UNIQUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
**Default Industries:** Technology, Healthcare, Finance, Real Estate, Retail, Manufacturing, Education, Consulting, Marketing, Other

---

## 5. Mobile App Architecture

### 5.1 Navigation Structure

```
RootNavigator
├── AuthNavigator (unauthenticated)
│   ├── LoginScreen
│   ├── RegisterScreen
│   └── OTPVerificationScreen
└── MainNavigator (authenticated)
    ├── Dashboard Tab
    │   ├── DashboardScreen
    │   └── NotificationsScreen
    ├── Leads Tab
    │   ├── LeadsScreen
    │   ├── AddLeadScreen
    │   ├── LeadDetailScreen
    │   └── BusinessCardScannerScreen
    ├── Pipeline Tab
    │   └── PipelineScreen
    ├── Contacts Tab
    │   ├── ContactsScreen
    │   ├── AddContactScreen
    │   ├── ContactDetailScreen
    │   └── BusinessCardScannerScreen
    └── Settings Tab
        ├── SettingsScreen
        ├── ProfileScreen
        ├── OrganizationScreen
        ├── TeamMembersScreen
        ├── TeamActivityScreen
        ├── IntegrationsScreen
        ├── FacebookIntegrationScreen
        ├── SocialLeadsScreen
        ├── PlansScreen
        ├── BillingHistoryScreen
        ├── RemindersScreen
        └── AnalyticsScreen
```

### 5.2 Context Providers

#### AuthContext
Manages user authentication state:
- `user` - Current user object
- `token` - JWT token
- `organization` - Current organization
- `login()` - Login function
- `logout()` - Logout function
- `updateUser()` - Update user data

#### ThemeContext
Manages app theme:
- `isDarkMode` - Current theme state
- `toggleTheme()` - Toggle dark/light mode

### 5.3 API Service Architecture

Located in `src/services/api.js`, the API service includes:

| Service | Description |
|---------|-------------|
| `authService` | Login, register, OTP, Google auth |
| `leadsService` | CRUD operations for leads |
| `contactsService` | CRUD operations for contacts |
| `dashboardService` | Dashboard stats |
| `pipelineService` | Pipeline stages and leads |
| `organizationService` | Organization management |
| `teamService` | Team member management |
| `subscriptionService` | Subscription plans |
| `integrationsService` | Integration management |
| `socialLeadsService` | Social media leads |
| `remindersService` | Follow-up reminders |
| `callLogsService` | Call logging |
| `voiceNotesService` | Voice notes |
| `analyticsService` | Analytics and reporting |

### 5.4 Key Components

| Component | Purpose |
|-----------|---------|
| `NetworkBanner` | Shows offline status |
| `SyncStatusBar` | Shows sync progress |
| `VoiceNoteRecorder` | Record audio notes |
| `VoiceNotesList` | Display voice notes |
| `AddReminderModal` | Create reminders |
| `CallLogModal` | Log phone calls |
| `EmptyState` | Empty list placeholder |
| `ErrorMessage` | Error display |

---

## 6. Environment Variables & Secrets

### 6.1 Required Secrets

| Secret | Description | Required |
|--------|-------------|----------|
| `BREVO_API_KEY` | Brevo email service API key | Yes |

### 6.2 Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | Auto-provided by Replit |
| `PORT` | Server port | 5000 |
| `FACEBOOK_VERIFY_TOKEN` | Meta webhook verification | `trax_omni_verify_token_2024` |

### 6.3 JWT Configuration

Located in `backend/src/config/jwt.js`:
- Token expiration: 7 days
- Secret: Uses environment variable or generates secure random

### 6.4 Mobile App Configuration

Located in `trax-omni-mobile/src/config/index.js`:
```javascript
const config = {
  apiUrl: 'https://trax-omni-mobile-1-zip--3ddigitalmediaa.replit.app/api'
};
```

For EAS builds, configure in `eas.json`:
```json
{
  "build": {
    "preview": {
      "env": {
        "EXPO_PUBLIC_API_URL": "https://your-backend-url/api"
      }
    }
  }
}
```

---

## 7. Integrations

### 7.1 Brevo Email Service

**Purpose:** Send OTP codes and welcome emails

**Configuration:**
- Sender Email: `info@uitrax.com`
- Sender Name: `Trax Omni`
- Templates: OTP verification, Welcome email

**Usage:**
```javascript
const { sendOTPEmail, sendWelcomeEmail } = require('./services/email');

await sendOTPEmail('user@example.com', '123456');
await sendWelcomeEmail('user@example.com', 'John');
```

### 7.2 Facebook/Instagram Lead Ads

**Purpose:** Import leads from Meta Lead Ads automatically

**Webhook URL:** `https://your-backend-url/api/facebook-leads/webhook`
**Verify Token:** `trax_omni_verify_token_2024` (configurable)

**Features:**
- Automatic lead import from Facebook pages
- Automatic lead import from Instagram accounts
- Auto-convert to CRM leads (configurable)
- Manual lead conversion
- Lead form selection

**Setup Steps:**
1. Create Meta App in Facebook Developers
2. Configure Lead Ads webhook
3. Add Page access token in integrations
4. Enable auto-import if desired

### 7.3 WhatsApp Integration

**Purpose:** One-click WhatsApp messaging from leads/contacts

**Implementation:** Uses `Linking.openURL()` to open WhatsApp with pre-filled message

### 7.4 Google OAuth

**Purpose:** Alternative login method

**Implementation:** Uses mobile Google Sign-In SDK

---

## 8. Setup Instructions

### 8.1 Backend Setup

1. **Install Dependencies:**
   ```bash
   cd backend
   npm install
   ```

2. **Configure Environment:**
   - Ensure `DATABASE_URL` is set (automatic on Replit)
   - Add `BREVO_API_KEY` secret

3. **Start Server:**
   ```bash
   npm start
   # or
   node src/index.js
   ```

4. **Verify:**
   ```bash
   curl http://localhost:5000/api/health
   ```

### 8.2 Mobile App Setup

1. **Install Dependencies:**
   ```bash
   cd trax-omni-mobile
   npm install
   ```

2. **Configure API URL:**
   Edit `src/config/index.js` with your backend URL

3. **Start Development:**
   ```bash
   npm start
   # or
   npx expo start
   ```

4. **Run on Device:**
   - Scan QR code with Expo Go app
   - Or use Android/iOS emulator

### 8.3 Building APK

1. **Login to Expo:**
   ```bash
   npx eas login
   ```

2. **Build Preview APK:**
   ```bash
   npx eas build --platform android --profile preview
   ```

3. **Build Production (AAB):**
   ```bash
   npx eas build --platform android --profile production
   ```

---

## 9. Deployment

### 9.1 Backend Deployment (Replit)

The backend is automatically deployed on Replit. The workflow is configured to:
- Run on port 5000
- Auto-restart on changes
- Use PostgreSQL database

### 9.2 Mobile App Deployment

**APK for Testing:**
```bash
npx eas build --platform android --profile preview
```

**Google Play Store:**
```bash
npx eas build --platform android --profile production
npx eas submit --platform android
```

**Apple App Store:**
```bash
npx eas build --platform ios --profile production
npx eas submit --platform ios
```

---

## 10. Features Overview

### 10.1 Lead Scoring System

Leads are scored 0-100 based on:
- **Engagement:** Activities, calls, notes
- **Value:** Deal value amount
- **Recency:** Recent activity
- **Completeness:** Contact info filled

**Score Categories:**
| Score | Category | Color |
|-------|----------|-------|
| 70-100 | Hot | Red |
| 40-69 | Warm | Orange |
| 0-39 | Cold | Blue |

### 10.2 Offline Mode

- Detects network status automatically
- Shows offline banner when disconnected
- Queues actions for sync when online
- Auto-syncs pending changes

### 10.3 Business Card Scanner

- Camera capture or gallery selection
- Image preview with data entry form
- Quick add to contacts or leads

### 10.4 Voice Notes

- Record audio notes for leads/contacts
- Playback within app
- Optional transcription field
- Stored as base64 in database

### 10.5 Team Activity Tracking

All actions are logged:
- Lead/contact creation, updates, deletions
- Calls made
- Voice notes recorded
- Stage changes

---

## Appendix A: Error Codes

| Code | Message | Description |
|------|---------|-------------|
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Missing or invalid token |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Resource not found |
| 500 | Internal Server Error | Server error |

## Appendix B: Status Values

**Lead Status:**
- `new` - New lead
- `contacted` - Contact made
- `qualified` - Qualified lead
- `proposal` - Proposal sent
- `negotiation` - In negotiation
- `won` - Deal won
- `lost` - Deal lost

**Contact Type:**
- `lead` - Potential customer
- `customer` - Existing customer
- `partner` - Business partner
- `vendor` - Vendor/supplier

**Reminder Type:**
- `follow_up` - Follow-up call/meeting
- `meeting` - Scheduled meeting
- `call` - Phone call reminder
- `email` - Email reminder
- `task` - General task

---

*Documentation generated for Trax Omni CRM v1.0.0*
