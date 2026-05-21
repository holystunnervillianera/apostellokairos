# Apostello Kairos

**Replace Your Expensive Expert Roles with AI-Driven Systems**

Apostello Kairos is a production-ready platform that provides AI-powered solutions to replace expensive expert roles (CTOs, Growth Leads, Product Managers, and more) with autonomous, intelligent systems that deliver results at a fraction of the cost.

## Features

### 🤖 Autonomous AI Agents
- **8 Specialized Agents** - CTO, Growth Lead, Product Manager, Sales, Marketing, Operations, Analytics, and Support
- **Manager Agent** - Orchestrates all agents and communicates with you
- **Real-time Collaboration** - Agents work together to solve complex problems
- **Continuous Learning** - Improves performance over time

### 💳 Stripe Payment Integration
- Professional branded checkout experience
- Guest checkout (no login required)
- Secure payment processing
- Instant product delivery
- Email notifications

### 📦 Digital Product Delivery
- Automatic download link generation
- Secure file access with signed URLs
- Product purchase tracking
- Customer dashboard

### 🎯 Command Center Dashboard
- Real-time operational metrics
- Agent performance monitoring
- Natural language chat interface
- Autonomous operations management

## Quick Start

### Prerequisites
- Node.js 22.13.0+
- pnpm
- MySQL/TiDB database
- Stripe account (for payments)

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/apostellokairos.git
cd apostellokairos

# Install dependencies
pnpm install

# Set up environment variables
cp .env.example .env

# Configure your database and Stripe keys in .env

# Start development server
pnpm dev
```

### Deployment to Railway

1. Connect your GitHub repository to Railway
2. Set environment variables:
   - `DATABASE_URL` - Your database connection string
   - `STRIPE_SECRET_KEY` - Your Stripe secret key
   - `STRIPE_PUBLISHABLE_KEY` - Your Stripe publishable key
   - `JWT_SECRET` - Session signing secret
   - `VITE_APP_ID` - OAuth application ID
   - `OAUTH_SERVER_URL` - OAuth server URL

3. Railway will automatically build and deploy your application

## Architecture

### Frontend
- React 19 + Tailwind CSS 4
- tRPC for type-safe API calls
- Responsive design

### Backend
- Express.js + tRPC
- Autonomous agent system
- Stripe payment processing
- Database persistence

### Database
- MySQL/TiDB
- Drizzle ORM
- Automatic migrations

## Payment Integration

The platform includes a complete Stripe integration:

1. **Checkout Page** - Professional branded experience
2. **Guest Support** - No account required
3. **Payment Verification** - Real-time confirmation
4. **Webhook Handling** - Automatic order processing
5. **Product Delivery** - Instant access after payment

## Autonomous Agents

### Available Agents
- **CTO Kit** - Technical architecture, system design, code review
- **Growth Lead** - Marketing strategy, user acquisition, retention
- **Product Manager** - Feature prioritization, roadmap planning
- **Sales Blitz** - Sales automation, lead generation, closing
- **Marketing Automation** - Campaign management, content creation
- **Operations Manager** - Process optimization, efficiency
- **Analytics Expert** - Data analysis, insights, reporting
- **Support Agent** - Customer service, issue resolution

## Testing

```bash
# Run all tests
pnpm test

# Run tests in watch mode
pnpm test:watch

# Check TypeScript
pnpm check
```

## Development

```bash
# Start dev server
pnpm dev

# Build for production
pnpm build

# Start production server
pnpm start

# Format code
pnpm format
```

## Environment Variables

Required environment variables:

```
DATABASE_URL=mysql://user:password@host/database
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
JWT_SECRET=your-secret-key
VITE_APP_ID=your-app-id
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://manus.im
OWNER_NAME=Your Name
OWNER_OPEN_ID=your-open-id
```

## Support

For issues, questions, or feature requests, please open an issue on GitHub.

## License

MIT

---

**Apostello Kairos** - Bringing expert-level AI to your business, instantly.
