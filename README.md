# Startuphub

A comprehensive platform for startup management, connecting founders, investors, and teams to streamline startup operations, track progress, and facilitate successful funding rounds.

## 🚀 Features

### For Founders
- **Dashboard**: Comprehensive overview of startup metrics, tasks, and milestones
- **Analytics**: Detailed performance tracking with execution and validation scores
- **Milestone Management**: Create, track, and manage startup milestones
- **Team Management**: Invite and manage team members
- **Pitch Management**: Create and send pitches to investors
- **Startup Profile**: Complete startup information and settings

### For Investors
- **Dashboard**: Portfolio overview and investment tracking
- **Inbox**: Manage incoming pitches from startups
- **Portfolio Analytics**: Performance metrics for investments
- **Investment Tracking**: Monitor startup progress and returns

### For Teams
- **Dashboard**: Team performance and task management
- **Task Management**: Assign, track, and complete tasks
- **Notifications**: Stay updated on team activities
- **Performance Analytics**: Individual and team performance metrics

### Marketplace
- **Startup Discovery**: Browse and filter startups by domain, stage, and location
- **Funding Activity**: Track recent funding rounds and deals
- **Top Startups**: Featured successful startups

## 🛠️ Tech Stack

- **Frontend**: React 18, TypeScript, Vite
- **Styling**: Tailwind CSS, shadcn-ui components
- **Backend**: Supabase (PostgreSQL, Authentication, Real-time)
- **Charts**: Recharts for data visualization
- **Icons**: Lucide React
- **Forms**: React Hook Form with Zod validation
- **State Management**: TanStack Query for server state
- **Routing**: React Router DOM
- **Authentication**: Clerk (alternative to Supabase Auth)
- **Deployment**: Vercel

## 📋 Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Supabase account (for backend services)

## 🚀 Getting Started

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/shivsingh2005/Startuphub.git
   cd Startuphub
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**

   Create a `.env` file in the root directory and add your environment variables:

   ```env
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

   The application will be available at `http://localhost:8081`

### Build for Production

```bash
npm run build
```

### Run Tests

```bash
npm run test
```

### Linting

```bash
npm run lint
```

## 📁 Project Structure

```
src/
├── api/                    # API utilities
├── components/
│   ├── ui/                # Reusable UI components (shadcn-ui)
│   ├── landing/           # Landing page components
│   ├── layout/            # Layout components for different user types
│   ├── marketplace/       # Marketplace components
│   └── ...
├── hooks/                 # Custom React hooks
├── lib/                   # Utilities and configurations
├── pages/                 # Page components
│   ├── founder/           # Founder-specific pages
│   ├── investor/          # Investor-specific pages
│   ├── team/              # Team-specific pages
│   └── ...
├── supabaseClient.ts      # Supabase client configuration
├── App.tsx               # Main App component
└── main.tsx              # Application entry point
```

## 🔧 Configuration

### Supabase Setup

1. Create a new project on [Supabase](https://supabase.com)
2. Run the SQL scripts in `supabase-schema.sql` and `supabase-setup-clean.sql`
3. Update your environment variables with the project URL and anon key

### Clerk Authentication (Optional)

If using Clerk instead of Supabase Auth:

1. Create a project on [Clerk](https://clerk.com)
2. Add the publishable key to your environment variables

## 🚀 Deployment

### Vercel (Recommended)

1. Connect your GitHub repository to Vercel
2. Add environment variables in Vercel dashboard
3. Deploy automatically on push to main branch

### Manual Deployment

1. Build the project: `npm run build`
2. Deploy the `dist` folder to your hosting provider

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a pull request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For support, email support@startuphub.com or join our Discord community.

## 🙏 Acknowledgments

- [shadcn-ui](https://ui.shadcn.com/) for the beautiful component library
- [Supabase](https://supabase.com/) for the backend infrastructure
- [Tailwind CSS](https://tailwindcss.com/) for styling
- [React](https://reactjs.org/) for the frontend framework
