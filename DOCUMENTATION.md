# FinSight - Fraud Detection Platform Documentation

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Installation and Setup](#installation-and-setup)
4. [Configuration](#configuration)
5. [Features](#features)
6. [API Reference](#api-reference)
7. [Authentication](#authentication)
8. [Fraud Detection System](#fraud-detection-system)
9. [Database Schema](#database-schema)
10. [User Guide](#user-guide)
11. [Development](#development)
12. [Deployment](#deployment)
13. [Troubleshooting](#troubleshooting)

---

## Overview

FinSight is a comprehensive fraud detection and analytics platform designed for financial institutions, payment processors, and fintech companies. The system provides real-time transaction monitoring, automated fraud detection using rule-based and statistical methods, AI-powered analysis, and comprehensive reporting capabilities.

### Primary Objectives

- Real-time fraud detection and transaction monitoring
- Automated risk assessment using multiple detection methods
- AI-powered explanations for flagged transactions
- Comprehensive analytics and reporting
- Customizable fraud detection rules
- Compliance with German financial regulations (HGB standards)

### Target Market

The platform is designed for the German market, specifically Berlin, with full compliance to Handelsgesetzbuch (HGB) standards, German validation requirements, and localized user interface.

---

## Architecture

### Technology Stack

**Frontend:**
- Next.js 15 (App Router)
- React 18
- TypeScript
- TailwindCSS
- shadcn/ui components

**Backend:**
- Next.js API Routes
- Prisma ORM
- Node.js runtime

**Database:**
- SQLite (development)
- PostgreSQL compatible (production)

**AI Integration:**
- Google Genkit
- Google Gemini 2.5 Flash

**Authentication:**
- JWT (JSON Web Tokens)
- API Key authentication

**Export Libraries:**
- jsPDF for PDF generation
- XLSX for Excel generation
- Native CSV generation

### Project Structure

```
FinSight/
├── prisma/
│   ├── schema.prisma          # Database schema definition
│   └── seed.ts                # Database seeding script
├── src/
│   ├── ai/                    # AI/Genkit integration
│   ├── app/                   # Next.js app router pages
│   │   ├── (app)/             # Protected application routes
│   │   ├── (auth)/            # Authentication routes
│   │   └── api/               # API endpoints
│   ├── components/            # React components
│   │   ├── dashboard/         # Dashboard-specific components
│   │   ├── forms/             # Form components
│   │   └── shared/            # Shared UI components
│   ├── contexts/              # React contexts (auth, etc.)
│   ├── lib/                   # Core libraries
│   │   ├── api.ts             # Data access layer
│   │   ├── auth/              # Authentication utilities
│   │   ├── db.ts              # Prisma client
│   │   ├── export/            # Export functionality
│   │   ├── fraud-detection.ts # Fraud detection engine
│   │   ├── types.ts           # TypeScript type definitions
│   │   ├── utils.ts           # Utility functions
│   │   └── validation/        # Validation schemas
│   └── hooks/                 # Custom React hooks
└── public/                    # Static assets
```

---

## Installation and Setup

### Prerequisites

- Node.js 18 or higher
- npm or yarn package manager
- Git (for version control)

### Step 1: Install Dependencies

```bash
npm install
```

This will install all required dependencies including Next.js, React, Prisma, and other libraries.

### Step 2: Environment Configuration

Create a `.env` file in the root directory with the following variables:

```env
# Database Configuration
DATABASE_URL="file:./dev.db"

# Google AI API Key (for AI narrative generation)
GOOGLE_GENAI_API_KEY="your-api-key-here"

# JWT Secret (for authentication)
JWT_SECRET="your-super-secret-jwt-key-change-in-production"

# API Keys (comma-separated, optional)
API_KEYS="key1,key2,key3"

# JWT Expiration (optional, default: 7d)
JWT_EXPIRES_IN="7d"
```

**Note:** The Google AI API key is optional. The application will function without it, but AI narrative generation will not be available. Obtain an API key from Google AI Studio.

### Step 3: Database Setup

Generate Prisma Client and initialize the database:

```bash
# Generate Prisma Client
npm run db:generate

# Create database and tables
npm run db:push

# Seed database with sample data
npm run db:seed
```

The seed script will create sample users, transactions, fraud rules, and merchant categories for testing purposes.

### Step 4: Start Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:9002`

---

## Configuration

### Environment Variables

**DATABASE_URL**
- Format: `file:./dev.db` (SQLite) or PostgreSQL connection string
- Required: Yes
- Description: Database connection string

**GOOGLE_GENAI_API_KEY**
- Format: String
- Required: No (optional for AI features)
- Description: Google AI API key for narrative generation

**JWT_SECRET**
- Format: String (minimum 32 characters recommended)
- Required: Yes (for authentication)
- Description: Secret key for JWT token signing

**API_KEYS**
- Format: Comma-separated strings
- Required: No
- Description: API keys for service-to-service authentication

**JWT_EXPIRES_IN**
- Format: Time string (e.g., "7d", "24h")
- Required: No (default: "7d")
- Description: JWT token expiration time

### Database Configuration

The application uses Prisma ORM for database management. The schema is defined in `prisma/schema.prisma`. For production, update the `DATABASE_URL` to point to a PostgreSQL database.

---

## Features

### Core Features

**Dashboard**
- Real-time transaction monitoring
- Key performance indicators (KPIs)
- Transaction volume charts (hourly, daily, weekly)
- Suspicious transaction alerts
- High-risk user identification
- Merchant category analytics
- Transaction heatmap visualization

**Transaction Management**
- View all transactions with pagination
- Filter by category, status, amount, date range
- Search transactions by merchant, user, or category
- Create new transactions
- View transaction details
- Resolve suspicious transactions
- Export transactions in multiple formats

**Fraud Detection**
- Automatic evaluation on transaction creation
- Rule-based detection system
- Statistical anomaly detection (Z-score)
- Pattern analysis (rapid transactions, new devices)
- Custom fraud rules management
- Real-time risk scoring

**User Management**
- User profiles with risk scores
- Transaction history per user
- User behavior analysis
- Device tracking
- Location monitoring

**Rule Management**
- Create custom fraud detection rules
- Enable/disable rules dynamically
- Edit existing rules
- Delete rules
- Rule-based transaction evaluation

**Analytics and Reporting**
- Comprehensive analytics dashboard
- Transaction volume analysis
- Risk distribution charts
- Category breakdown
- User risk assessment
- Export capabilities (PDF, Excel, CSV)

**AI-Powered Analysis**
- Natural language explanations for flagged transactions
- Contextual fraud analysis
- Integration with Google Gemini AI
- Human-readable narratives

### Advanced Features

**Export Functionality**
- PDF export with multiple templates (Standard, Detailed, Executive, Compliance)
- Excel export with multiple sheets and formatting
- CSV export with German format (semicolon-separated)
- Custom report templates
- Industrial-grade report generation

**Authentication System**
- JWT-based authentication
- API key support
- Protected routes
- Session management
- User context throughout application

**German Market Compliance**
- German validation standards
- HGB-compliant reporting
- German date and number formats
- Localized user interface
- German error messages

---

## API Reference

### Authentication Endpoints

**POST /api/auth/login**
Authenticate user and receive JWT token.

Request Body:
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

Response:
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "user-id",
    "email": "user@example.com",
    "name": "User Name"
  }
}
```

**POST /api/auth/generate-key**
Generate API key for service-to-service authentication.

Headers: `Authorization: Bearer <token>`

Request Body:
```json
{
  "name": "API Key Name",
  "permissions": ["read:transactions", "write:transactions"]
}
```

### Transaction Endpoints

**GET /api/transactions**
Retrieve paginated transactions with optional filters.

Query Parameters:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 10, max: 100)
- `userId`: Filter by user ID
- `category`: Filter by category
- `status`: Filter by status
- `minAmount`: Minimum amount
- `maxAmount`: Maximum amount
- `startDate`: Start date (ISO format)
- `endDate`: End date (ISO format)

Headers: `Authorization: Bearer <token>` or `X-API-Key: <key>`

**POST /api/transactions/create**
Create a new transaction.

Request Body:
```json
{
  "userId": "user-id",
  "amount": 100.50,
  "merchant": "Merchant Name",
  "category": "Shopping",
  "location": "Berlin, DE",
  "deviceId": "device-123"
}
```

**GET /api/transactions/suspicious**
Retrieve all suspicious transactions.

**GET /api/transactions/export**
Export transactions in various formats.

Query Parameters:
- `format`: Export format (csv, pdf, excel, xlsx)
- `template`: Template type (standard, detailed, executive, compliance)
- `page`: Page number
- `limit`: Max transactions (max: 100)

### User Endpoints

**GET /api/users/:id**
Retrieve user details with transaction history.

### Rule Endpoints

**GET /api/rules**
Retrieve all fraud detection rules.

**POST /api/rules**
Create a new fraud detection rule.

**PUT /api/rules/:id**
Update an existing rule.

**DELETE /api/rules/:id**
Delete a fraud detection rule.

### Analytics Endpoints

**GET /api/analytics/overview**
Retrieve dashboard analytics data.

### Search Endpoint

**GET /api/search?q=query**
Search transactions and users.

Query Parameters:
- `q`: Search query (minimum 2 characters)

---

## Authentication

### JWT Authentication

The application uses JSON Web Tokens (JWT) for user authentication. After successful login, a token is returned and should be included in subsequent requests.

**Usage:**
```
Authorization: Bearer <token>
```

### API Key Authentication

For service-to-service authentication, API keys can be used:

**Usage:**
```
X-API-Key: <api-key>
```

### Protected Routes

All API routes except `/api/auth/login` require authentication. The middleware automatically validates tokens and API keys.

### Session Management

Tokens are stored in browser localStorage and persist across sessions. Tokens expire after the configured time period (default: 7 days).

---

## Fraud Detection System

### Detection Methods

The fraud detection system employs three complementary methods:

**1. Rule-Based Detection**
- Evaluates transactions against enabled fraud rules
- Customizable business rules
- Examples: High amount threshold, new device detection, rapid transactions

**2. Statistical Anomaly Detection**
- Calculates Z-score for transaction amounts
- Compares against user's historical average
- Flags transactions with Z-score > 2 (statistically unusual)

**3. Pattern Analysis**
- Detects rapid transaction patterns (multiple transactions in short time)
- Identifies new devices (device fingerprinting)
- Identifies new locations (geographic anomalies)
- Tracks user behavior patterns

### Default Fraud Rules

The system includes several default fraud detection rules:

- **High Amount**: Flags transactions above €500
- **New Device & Location**: Flags transactions from new devices in new locations
- **Rapid Transactions**: Flags multiple transactions within 10 minutes
- **High-Risk Category**: Flags transactions in risky categories (Gaming, Finance, Crypto)

### Custom Rules

Users can create custom fraud detection rules through the Rules management interface. Rules can be enabled or disabled dynamically without code changes.

### Risk Scoring

Each transaction receives a risk score based on:
- Number of fraud rules matched
- Statistical anomaly score
- Pattern analysis results
- User's historical risk score

---

## Database Schema

### User Model

```prisma
model User {
  id          String    @id @default(cuid())
  name        String
  email       String    @unique
  avatarUrl   String?
  riskScore   Int       @default(0)
  lastLogin   DateTime
  location    String
  transactions Transaction[]
  devices     Device[]
}
```

### Transaction Model

```prisma
model Transaction {
  id              String    @id @default(cuid())
  userId          String
  amount          Float
  timestamp       DateTime  @default(now())
  merchant        String
  category        String
  location        String
  deviceId        String
  status          String    @default("pending")
  isSuspicious    Boolean   @default(false)
  suspicionReason String?   // JSON array of reasons
  user            User      @relation(fields: [userId], references: [id])
}
```

### FraudRule Model

```prisma
model FraudRule {
  id          String   @id @default(cuid())
  name        String
  description String
  condition   String
  isEnabled   Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

### Device Model

```prisma
model Device {
  id          String   @id @default(cuid())
  deviceId    String   @unique
  userId      String
  firstSeen   DateTime @default(now())
  lastSeen    DateTime @default(now())
  user        User     @relation(fields: [userId], references: [id])
}
```

### MerchantCategory Model

```prisma
model MerchantCategory {
  id        String   @id @default(cuid())
  name      String   @unique
  riskLevel Int      @default(50)
}
```

---

## User Guide

### Getting Started

1. **Login**: Navigate to the login page and enter your credentials
2. **Dashboard**: View the main dashboard for an overview of transactions and analytics
3. **Transactions**: Browse and manage transactions
4. **Suspicious**: Review flagged transactions
5. **Users**: View user profiles and risk scores
6. **Rules**: Manage fraud detection rules
7. **Reports**: Generate and export reports

### Creating Transactions

1. Navigate to the Transactions page
2. Click "Transaktion erstellen" (Create Transaction)
3. Fill in the form:
   - Select a user
   - Enter amount (German format: comma for decimal)
   - Enter merchant name
   - Select category
   - Enter location (format: "City, Country")
   - Enter device ID
4. Submit the form
5. The transaction will be automatically evaluated for fraud

### Managing Fraud Rules

1. Navigate to the Rules page
2. View all existing rules
3. Toggle rules on/off using the switch
4. Click the menu (three dots) to edit or delete rules
5. Click "Add Rule" to create new rules

### Exporting Data

1. Navigate to the Transactions page
2. Click the "Export" dropdown
3. Select format and template:
   - CSV: Standard format
   - PDF: Standard, Detailed, Executive, or Compliance templates
   - Excel: Standard, Detailed, Executive, Compliance, or Analytical templates
4. File will download automatically

### Generating AI Narratives

1. Navigate to the Suspicious Transactions page
2. Click on a suspicious transaction
3. Click "Generate AI Narrative"
4. Wait for AI analysis (requires Google AI API key)
5. Review the natural language explanation

---

## Development

### Available Scripts

```bash
# Development
npm run dev              # Start development server
npm run build            # Build for production
npm run start            # Start production server
npm run lint             # Run ESLint
npm run typecheck        # Run TypeScript type checking

# Database
npm run db:generate      # Generate Prisma Client
npm run db:push          # Push schema changes to database
npm run db:seed          # Seed database with sample data

# AI Development
npm run genkit:dev       # Start Genkit AI development server
npm run genkit:watch     # Start Genkit with watch mode
```

### Code Structure

**Components**: Located in `src/components/`, organized by feature
**Pages**: Located in `src/app/`, using Next.js App Router
**API Routes**: Located in `src/app/api/`, RESTful endpoints
**Utilities**: Located in `src/lib/`, reusable functions and utilities
**Types**: Defined in `src/lib/types.ts`

### Adding New Features

1. Create components in appropriate directory
2. Add API routes if needed
3. Update database schema if required
4. Add validation schemas for German compliance
5. Update TypeScript types
6. Test thoroughly

### Testing

The application includes sample data seeded in the database. Use Prisma Studio to view and modify data:

```bash
npx prisma studio
```

This opens a GUI at `http://localhost:5555` for database management.

---

## Deployment

### Production Checklist

1. **Environment Variables**: Set all required environment variables
2. **Database**: Configure PostgreSQL database connection
3. **JWT Secret**: Generate a strong, random JWT secret
4. **API Keys**: Configure secure API keys
5. **Google AI Key**: Set up Google AI API key for AI features
6. **Build**: Run `npm run build` to create production build
7. **Start**: Run `npm start` to start production server

### Database Migration

For production, migrate from SQLite to PostgreSQL:

1. Update `DATABASE_URL` in `.env`
2. Run `npm run db:push` to create tables
3. Run `npm run db:seed` to seed initial data (optional)

### Security Considerations

- Use strong JWT secrets (minimum 32 characters)
- Enable HTTPS in production
- Implement rate limiting
- Add request size limits
- Implement proper password hashing (currently accepts any password for existing users)
- Regular security audits
- Keep dependencies updated

---

## Troubleshooting

### Database Issues

**Problem**: Database connection errors

**Solution**:
1. Verify `DATABASE_URL` in `.env` is correct
2. Ensure database file exists (SQLite) or connection is valid (PostgreSQL)
3. Run `npm run db:push` to recreate tables
4. Run `npm run db:seed` to reseed data

### Authentication Issues

**Problem**: Cannot login or access protected routes

**Solution**:
1. Verify user exists in database
2. Check JWT_SECRET is set in `.env`
3. Clear browser localStorage and try again
4. Check browser console for errors

### AI Features Not Working

**Problem**: AI narrative generation fails

**Solution**:
1. Verify `GOOGLE_GENAI_API_KEY` is set in `.env`
2. Check API key is valid and has proper permissions
3. Review browser console for error messages
4. Check network requests in browser DevTools

### Export Issues

**Problem**: Exports not downloading

**Solution**:
1. Check browser popup blocker settings
2. Verify transactions exist in database
3. Check browser console for errors
4. Try different export format

### Build Errors

**Problem**: TypeScript or build errors

**Solution**:
1. Run `npm run typecheck` to identify issues
2. Ensure all dependencies are installed: `npm install`
3. Clear `.next` directory and rebuild
4. Check for missing type definitions

### Performance Issues

**Problem**: Slow page loads or API responses

**Solution**:
1. Check database query performance
2. Implement pagination for large datasets
3. Add database indexes if needed
4. Consider implementing caching
5. Review network requests in browser DevTools

---

## Support and Maintenance

### Logging

The application logs errors to the console. For production, implement structured logging to track:
- Authentication attempts
- API requests and responses
- Error occurrences
- Performance metrics

### Monitoring

Recommended monitoring for production:
- Application health checks
- Database connection status
- API response times
- Error rates
- User activity

### Updates

Keep the application updated:
- Regularly update dependencies: `npm update`
- Review security advisories
- Test updates in development environment
- Maintain database backups

---

## License

Private project. All rights reserved.

---

## Version History

**Version 1.0.0**
- Initial release
- Complete fraud detection system
- Dashboard and analytics
- Transaction management
- Rule management
- AI-powered analysis
- Export functionality
- Authentication system
- German market compliance

---

End of Documentation

