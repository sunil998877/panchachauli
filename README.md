# Fly Panchachuli - Blog & Experience Management System

A comprehensive web application for managing adventure experiences, blog posts, and site settings, built with Next.js 15, TypeScript, and MongoDB.

## 🚀 Getting Started

### Prerequisites
- Node.js 18.x or higher
- MongoDB instance (Local or Atlas)
- AWS S3 Bucket (for image uploads)

### Installation
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd panchachauli
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables:
   Create a `.env.local` file in the root directory and add the following:
   ```env
   MONGODB_URI=your_mongodb_uri
   NEXTAUTH_SECRET=your_nextauth_secret
   NEXT_AWS_REGION=your_aws_region
   NEXT_AWS_S3_BUCKET_NAME=your_bucket_name
   NEXT_AWS_ACCESS_KEY_ID=your_access_key
   NEXT_AWS_SECRET_ACCESS_KEY=your_secret_key
   ```

### Database Seeding
To create an initial admin account:
```bash
npm run seed
```

### Development
Run the development server:
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) to view the application.

## 📁 Project Structure

```text
├── api.services/      # Centralized API service layer & Axios interceptors
├── app/               # Next.js App Router
│   ├── (admin)/       # Admin panel routes (protected)
│   ├── (website)/     # Public website routes
│   └── api/           # Backend API endpoints
├── components/        # Reusable UI components
│   ├── admin/         # Admin-specific components
│   ├── common/        # Shared components (Nav, Footer)
│   ├── ui/            # Base UI components (shadcn/ui style)
│   └── website/       # Website-specific components
├── constants/         # Application constants (HTTP, Messages, Settings)
├── contexts/          # React Context providers (SiteSettings)
├── hooks/             # Custom React hooks (useWhatsApp, useSettings)
├── lib/               # Utility libraries (Auth, DB, S3, API handlers)
├── models/            # Mongoose models (Blog, Experience, User, etc.)
├── public/            # Static assets (images, PDFs)
├── scripts/           # Maintenance scripts (seeding)
├── services/          # Backend business logic (BlogService, AuthService)
└── types/             # TypeScript interfaces and types
```

## 🛠️ Tech Stack
- **Framework:** [Next.js 15](https://nextjs.org/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Database:** [MongoDB](https://www.mongodb.com/) with [Mongoose](https://mongoosejs.com/)
- **Authentication:** [NextAuth.js](https://next-auth.js.org/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Editor:** [TipTap](https://tiptap.dev/) (Rich Text Editor)
- **Icons:** [Lucide React](https://lucide.dev/)
- **Forms:** [React Hook Form](https://react-hook-form.com/) & [Zod](https://zod.dev/)

## 📝 Key Features
- **Admin Dashboard:** Manage blogs, experiences, and site settings.
- **Rich Text Editor:** Custom TipTap implementation for content creation.
- **Image Uploads:** Direct integration with AWS S3.
- **Responsive Design:** Optimized for mobile and desktop.
- **SEO Ready:** Customizable meta titles and descriptions for blogs.

## 📜 Available Scripts
- `npm run dev`: Starts the development server.
- `npm run build`: Builds the application for production.
- `npm run start`: Starts the production server.
- `npm run lint`: Runs ESLint for code quality.
- `npm run seed`: Seeds the database with an admin user.

---
Built for **Fly Panchachuli**.
# panchachauli
