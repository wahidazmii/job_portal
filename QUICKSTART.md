// QUICKSTART.md
# 🚀 BMPM Careers Portal - Quick Start Guide

**Status:** ✅ Production Ready | **Version:** 1.0.0 | **Updated:** April 2024

---

## ⚡ 5-Minute Setup

### Step 1: Prerequisites
```bash
# Check Node.js version (need 18+)
node --version

# Check npm (need 8+)
npm --version

# Make sure PostgreSQL is installed and running
psql --version
```

### Step 2: Initialize Project
```bash
# Copy environment template
cp .env.example .env.local

# Install dependencies
npm install
```

### Step 3: Database Setup
```bash
# Setup PostgreSQL database
createdb bmpm_careers

# Update DATABASE_URL in .env.local with your credentials

# Create tables
npm run db:push

# Load demo data
npm run db:seed
```

### Step 4: Run Application
```bash
npm run dev
```

### Step 5: Access Application
- **Homepage**: http://localhost:3000
- **Jobs**: http://localhost:3000/jobs
- **Login**: http://localhost:3000/login

---

## 🔑 Demo Login Credentials

After running `npm run db:seed`:

```
ADMIN ACCOUNT
Email: admin@bmpm.com
Password: admin123
Dashboard: /admin

RECRUITER ACCOUNTS
Email: recruiter1@bmpm.com
Password: recruiter123
Dashboard: /recruiter

CANDIDATE ACCOUNTS
Email: ahmad.wijaya@email.com
Password: candidate123
Dashboard: /dashboard
```

---

## 📋 Available Commands

```bash
npm run dev              # Start dev server (port 3000)
npm run build            # Build for production
npm start                # Start production server
npm run lint             # Run ESLint
npm run db:push          # Sync database schema
npm run db:seed          # Load demo data
npm run db:studio        # Open Prisma Studio (visual database)
```

---

## 🏗️ Project Architecture

```
Frontend (React/Next.js)
    ↓
Next.js API Routes
    ↓
Prisma ORM
    ↓
PostgreSQL Database
```

### Key Technologies
- **Frontend**: React 19, TypeScript
- **Framework**: Next.js 15 (App Router)
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Auth**: NextAuth.js 5
- **Styling**: Tailwind CSS
- **Forms**: React Hook Form
- **Validation**: Zod

---

## 📁 Important Files to Customize

### 1. Company Information
**File**: `app/page.tsx`
- Update company description
- Modify hero section text
- Change company details

### 2. Company Settings
**File**: `.env.local`
```env
NEXT_PUBLIC_COMPANY_NAME="PT Buana Megah Paper Mills"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

### 3. Database Schema
**File**: `prisma/schema.prisma`
- Add new tables
- Modify existing fields
- Update relationships

### 4. Colors & Theme
**File**: `tailwind.config.ts`
- Change primary color
- Update color palette
- Modify typography

### 5. Navigation
**File**: `components/Navbar.tsx`
- Add/remove nav links
- Update logo
- Modify header

---

## 🔄 Workflow

### For Candidates
```
Register → Login → Complete Profile → Browse Jobs → Apply → Track Status
```

### For Recruiters
```
Register → Login → Create Job → Review Applications → Interview → Hire
```

### For Admin
```
Login → Manage Users → View Reports → Configure Settings
```

---

## 📊 Database Tables

### Core Tables
1. **users** - User accounts (candidates, recruiters, admins)
2. **candidateProfile** - Candidate profile information
3. **jobs** - Job listings
4. **applications** - Job applications with status tracking

### Supporting Tables
5. **educations** - Education history
6. **experiences** - Work experience
7. **skills** - Technical skills
8. **notifications** - System notifications
9. **roles** - User role definitions

---

## 🔐 Environment Variables Explained

```env
# PostgreSQL Connection
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE"
# Example: postgresql://postgres:password@localhost:5432/bmpm_careers

# NextAuth Configuration
NEXTAUTH_URL="http://localhost:3000"
# In production: https://yourdomain.com

NEXTAUTH_SECRET="random-secret-key"
# Generate with: openssl rand -base64 32

# Optional: Cloudinary File Upload
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-key"
CLOUDINARY_API_SECRET="your-secret"
NEXT_PUBLIC_CLOUDINARY_PRESET="unsigned"
```

---

## 🎨 Customization Examples

### Change Primary Color
**File**: `tailwind.config.ts`

Before:
```ts
primary: { 700: "#15803D" }
```

After (e.g., to blue):
```ts
primary: { 700: "#2563EB" }
```

### Add New Navigation Link
**File**: `components/Navbar.tsx`

```tsx
const navLinks = [
  { href: "/jobs", label: "Lowongan Kerja" },
  { href: "/blog", label: "Blog" },  // Add this
  { href: "/contact", label: "Kontak" },  // Add this
];
```

### Update Company Name
**File**: `.env.local` & `app/layout.tsx`

```env
NEXT_PUBLIC_COMPANY_NAME="PT Buana Megah Paper Mills"
```

---

## 🚀 Deployment Quick Links

### Vercel (1-Click)
1. Push to GitHub
2. Go to vercel.com
3. Import repository
4. Set environment variables
5. Deploy!

**Time**: ~5 minutes

### Your Own Server
1. Setup Linux/Ubuntu
2. Install Node.js & PostgreSQL
3. Clone repository
4. Setup environment
5. Run with PM2
6. Configure Nginx
7. Setup SSL with Let's Encrypt

**Time**: ~1 hour

See **DEPLOYMENT.md** for detailed steps.

---

## 🧪 Testing Features

### Test Candidate Journey
1. Go to `/register`
2. Create new account
3. Complete profile
4. Go to `/jobs`
5. Click "Lihat Detail" on any job
6. Click "Lamar Sekarang"
7. View dashboard at `/dashboard`

### Test Recruiter Features
1. Login as recruiter@bmpm.com
2. Click Dashboard
3. Click "Buat Lowongan"
4. Fill form and submit
5. View applicants
6. Change application status

### Test Admin Features
1. Login as admin@bmpm.com
2. Click Admin Dashboard
3. View users and reports

---

## 📖 File Organization

### By Feature Type

**Pages** (`app/*/page.tsx`)
- Routes/screens
- Server-side logic
- MetaData

**Components** (`components/*.tsx`)
- Reusable UI
- Client-side logic
- Forms

**Library** (`lib/`)
- Utilities
- Configuration
- Database client

**Database** (`prisma/`)
- Schema definition
- Type generation
- Migrations

---

## 🆘 Common Issues & Solutions

### Issue: "Database connection failed"
```bash
# Solution 1: Check PostgreSQL is running
sudo systemctl status postgresql

# Solution 2: Verify DATABASE_URL
# Check .env.local file
# Format: postgresql://user:pass@localhost:5432/dbname

# Solution 3: Test connection
psql -U postgres -d bmpm_careers
```

### Issue: "Port 3000 already in use"
```bash
# Solution 1: Use different port
PORT=3001 npm run dev

# Solution 2: Kill process using port
# Mac/Linux:
lsof -ti:3000 | xargs kill -9

# Windows:
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

### Issue: "Module not found"
```bash
# Solution: Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
npm run dev
```

### Issue: "Prisma generation failed"
```bash
# Solution: Regenerate Prisma client
npx prisma generate
npm run db:push
```

---

## 📊 Performance Tips

### Optimize Database Queries
- Use `select` to fetch only needed fields
- Index frequently searched columns
- Avoid N+1 queries

### Frontend Optimization
- Use `next/Image` for images
- Lazy load components
- Minimize bundle size

### Caching Strategy
- Use `revalidateTag()` for ISR
- Cache API responses
- Use CDN for assets

---

## 🔒 Security Checklist

Before deploying:

- [ ] Change default demo passwords
- [ ] Generate strong NEXTAUTH_SECRET
- [ ] Enable HTTPS/SSL
- [ ] Set secure database password
- [ ] Configure CORS properly
- [ ] Enable rate limiting
- [ ] Setup environment variables
- [ ] Review Zod validations
- [ ] Check file upload limits
- [ ] Setup monitoring/logging

---

## 📚 Learning Resources

### For Next.js/React
- https://nextjs.org/docs
- https://react.dev
- https://www.youtube.com/watch?v=VzVEXO51XQ4

### For Database/Prisma
- https://www.prisma.io/docs
- https://www.postgresql.org/docs
- https://www.youtube.com/watch?v=y9aE-8JJVCY

### For Authentication
- https://next-auth.js.org
- https://auth0.com/blog/nextauth
- https://www.youtube.com/watch?v=W-fCjGIbMAE

### For Deployment
- https://vercel.com/docs
- https://www.digitalocean.com/community/tutorials
- https://www.nginx.com/resources/wiki/

---

## ✅ Pre-Launch Checklist

### Development
- [ ] All features tested
- [ ] No console errors
- [ ] Responsive design verified
- [ ] Forms validated
- [ ] Database seeded

### Configuration
- [ ] Environment variables set
- [ ] Database connected
- [ ] Authentication working
- [ ] File uploads configured
- [ ] Email service setup (optional)

### Deployment
- [ ] Production build succeeds
- [ ] All env vars configured
- [ ] Database migrated
- [ ] HTTPS enabled
- [ ] DNS configured

### Post-Launch
- [ ] Monitor logs
- [ ] Check performance
- [ ] Setup backups
- [ ] Configure monitoring
- [ ] Plan maintenance

---

## 📞 Getting Help

### Documentation
- 📖 **README.md** - Project overview
- 🚀 **DEPLOYMENT.md** - Deployment guide
- 📋 **PROJECT_SUMMARY.md** - Technical details

### Code References
- 🔐 `lib/auth.ts` - Authentication setup
- 🗄️ `prisma/schema.prisma` - Database schema
- 🎨 `tailwind.config.ts` - Styling configuration

### Online Resources
- GitHub Issues
- StackOverflow
- Next.js Discussions
- Prisma Discussions

---

## 🎯 Next Steps

1. **Setup Environment** (5 min)
   - Install dependencies
   - Configure database
   - Load demo data

2. **Explore Application** (10 min)
   - Login with demo accounts
   - Test candidate features
   - Test recruiter features
   - Test admin features

3. **Customize Project** (1-2 hours)
   - Update company info
   - Modify colors/theme
   - Add custom fields
   - Configure email

4. **Deploy to Production** (1 hour)
   - Choose deployment platform
   - Setup production database
   - Configure environment
   - Deploy

5. **Monitor & Maintain** (Ongoing)
   - Monitor performance
   - Backup data regularly
   - Update dependencies
   - Support users

---

## 🎉 Congratulations!

You now have a **production-ready recruitment portal**! 

Next:
- Customize for your company
- Deploy to production
- Add your team
- Start recruiting!

---

**Questions?** Refer to:
- README.md (overview)
- DEPLOYMENT.md (setup)
- PROJECT_SUMMARY.md (details)
- Code documentation (comments)

**Happy coding!** 🚀

---

**Last Updated**: April 26, 2024  
**Version**: 1.0.0  
**Status**: Production Ready
