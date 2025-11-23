# FinSight - Fraud Detection Platform

A comprehensive fraud detection and analytics platform for financial institutions, payment processors, and fintech companies.

## Quick Start

```bash
# Install dependencies
npm install

# Set up environment variables
# Create .env file with DATABASE_URL, GOOGLE_GENAI_API_KEY, JWT_SECRET

# Set up database
npm run db:generate
npm run db:push
npm run db:seed

# Start development server
npm run dev
```

The application will be available at `http://localhost:9002`

## Features

- Real-time fraud detection using rule-based and statistical methods
- AI-powered transaction analysis with natural language explanations
- Comprehensive analytics dashboard with visualizations
- Transaction management with filtering and search
- Custom fraud rule management
- Export functionality (PDF, Excel, CSV)
- German market compliance (HGB standards)
- JWT and API key authentication

## Technology Stack

- Next.js 15 (App Router)
- React 18 with TypeScript
- Prisma ORM
- SQLite (development) / PostgreSQL (production)
- Google Genkit with Gemini 2.5 Flash
- TailwindCSS and shadcn/ui

## Documentation

For complete documentation, see [DOCUMENTATION.md](./DOCUMENTATION.md)

The documentation includes:
- Detailed installation instructions
- API reference
- Authentication guide
- Fraud detection system overview
- Database schema
- User guide
- Development guidelines
- Deployment instructions
- Troubleshooting

## License

Private project. All rights reserved.

