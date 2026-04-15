# AI Interview Platform

A modern, full-stack interview platform that connects interviewees with interviewers for real-time video interviews with AI-powered question generation.

## 🚀 Features

- **User Authentication**: Secure auth via Clerk with role-based access (Interviewee/Interviewer)
- **Real-time Video Calls**: Video conferencing powered by Stream.io SDK
- **AI-Generated Questions**: Dynamic interview questions generated using Google Generative AI
- **Interview Scheduling**: Appointment booking system with availability management
- **User Dashboard**: Personalized dashboard for viewing appointments and earnings
- **Interviewer Directory**: Browse and explore available interviewers
- **Payment & Payouts**: Credit-based system with payout management
- **Feedback System**: Post-interview feedback collection
- **Responsive Design**: Fully responsive UI built with Tailwind CSS and Shadcn components
- **Security**: Rate limiting and protection via Arcjet

## 🛠️ Tech Stack

### Frontend
- **Framework**: [Next.js 16.2](https://nextjs.org/) with React 19
- **Styling**: Tailwind CSS 4, Shadcn/ui components
- **Video**: Stream.io Video React SDK
- **Chat**: Stream Chat React SDK
- **Animations**: Motion, Tailwind Animate CSS
- **Icons**: Lucide React
- **Theme**: Next Themes for dark/light mode

### Backend
- **Runtime**: Node.js with Next.js API routes
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: Clerk
- **AI**: Google Generative AI API
- **Security**: Arcjet
- **Real-time**: Stream.io (video, chat, notifications)

### Development
- **Build Tool**: Next.js
- **Linting**: ESLint
- **Package Manager**: npm

## 📋 Project Structure

```
├── app/                           # Next.js app directory
│   ├── (auth)/                   # Authentication pages
│   ├── (main)/                   # Main app pages
│   │   ├── appointments/         # Appointment management
│   │   ├── call/                 # Video call interface
│   │   ├── dashboard/            # User dashboard
│   │   ├── explore/              # Interviewer discovery
│   │   ├── interviewers/         # Interviewer profile pages
│   │   └── onboarding/           # User onboarding
│   └── api/                      # API routes
├── actions/                       # Server actions
├── components/                    # React components
│   ├── animate-ui/               # Animated UI components
│   ├── ui/                       # Core UI components
│   └── *.jsx                     # Feature components
├── hooks/                        # Custom React hooks
├── lib/                          # Utilities and helpers
│   ├── generated/                # Prisma client (auto-generated)
│   ├── arcjet.js                 # Security configuration
│   ├── checkUser.js              # User validation
│   ├── data.js                   # Constants and data
│   ├── helpers.js                # Helper functions
│   ├── prisma.js                 # Prisma client setup
│   └── utils.js                  # Utility functions
├── prisma/                       # Database schema & migrations
│   ├── schema.prisma             # Data model definition
│   ├── migrations/               # Database migrations
│   └── seed.js                   # Database seeding
└── public/                       # Static assets
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn
- PostgreSQL database
- Stream.io API credentials
- Google Generative AI API key
- Clerk API keys

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd ai-interview
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**

Create a `.env.local` file in the root directory with the following variables:
```
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/ai_interview

# Stream.io
NEXT_PUBLIC_STREAM_APP_ID=
STREAM_API_KEY=
STREAM_API_SECRET=

# Google Generative AI
GOOGLE_API_KEY=

# Arcjet (Security)
ARCJET_KEY=

# App Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

4. **Set up the database**
```bash
# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate deploy

# Seed database (optional)
node prisma/seed.js
```

5. **Run the development server**
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

## 📝 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## 🗄️ Database Schema

The application uses the following main models:
- **User**: Stores user profiles with role (INTERVIEWEE/INTERVIEWER)
- **Booking**: Manages interview appointments
- **Availability**: Tracks interviewer availability slots
- **CreditTransaction**: Records credit usage and transfers
- **Feedback**: Stores interview feedback
- **Payout**: Handles payout requests and tracking

## 🔐 Authentication & Authorization

- Uses Clerk for secure authentication
- Role-based access control (INTERVIEWEE, INTERVIEWER, UNASSIGNED)
- Protected routes and API endpoints
- Middleware for role validation

## 📞 Video Calling

- Powered by Stream.io Video SDK
- Real-time communication during interviews
- Screen sharing capabilities
- Recording and playback support

## 🤖 AI Features

- Google Generative AI generates contextual interview questions
- Questions are tailored based on skill level
- Dynamic question generation for each interview session

## 💰 Payment System

- Credit-based transaction system
- Track user credits and earnings
- Payout management for interviewers
- Transaction history and reporting

## 🔒 Security

- Arcjet rate limiting and DDoS protection
- Input validation and sanitization
- API key rotation support
- CORS and CSRF protection

## 📱 UI/UX

- Dark mode and light mode support
- Fully responsive design
- Smooth animations with Motion
- Accessible components via Shadcn/ui
- Toast notifications via Sonner

## 📈 Future Enhancements

- Video session recording and playback
- Advanced interview analytics
- Interviewer ratings and reviews
- Certificate generation
- Skills marketplace
- Interview preparation materials

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Create a feature branch (`git checkout -b feature/amazing-feature`)
2. Commit your changes (`git commit -m 'Add amazing feature'`)
3. Push to the branch (`git push origin feature/amazing-feature`)
4. Open a Pull Request

## 📄 License

This project is private and proprietary.

## 🆘 Support

For issues and feature requests, please create an issue in the repository.

## 🔗 Links

- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs/)
- [Stream.io Documentation](https://getstream.io/documentation/)
- [Clerk Documentation](https://clerk.com/docs)
- [Google AI Documentation](https://ai.google.dev/)
