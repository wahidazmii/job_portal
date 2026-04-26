// README.md
# 🏢 BMPM Careers Portal

**Internal Recruitment Portal** untuk PT Buana Megah Paper Mills - Sistem manajemen karir dan rekrutmen modern dengan teknologi terkini.

## ✨ Features

### 👥 Untuk Kandidat
- ✅ Registrasi & Login
- ✅ Kelola Profil & CV
- ✅ Lihat semua Lowongan Kerja
- ✅ Apply ke Lowongan
- ✅ Track Status Aplikasi
- ✅ Simpan Lowongan Favorit
- ✅ Dapatkan Notifikasi
- ✅ Dashboard Personal

### 👔 Untuk Recruiter
- ✅ Dashboard Analytics
- ✅ Buat & Kelola Lowongan
- ✅ Lihat Daftar Pelamar
- ✅ Filter & Search Kandidat
- ✅ Download CV Pelamar
- ✅ Update Status Aplikasi
- ✅ Kirim Notifikasi ke Kandidat

### ⚙️ Untuk Admin
- ✅ Manage Users (Candidate, Recruiter)
- ✅ Website Settings
- ✅ Reports Dashboard
- ✅ System Analytics

---

## 🛠 Tech Stack

- **Frontend**: React 19, Next.js 15 App Router, TypeScript
- **Styling**: Tailwind CSS 3, shadcn/ui
- **Backend**: Next.js Server Actions, API Routes
- **Database**: PostgreSQL + Prisma ORM
- **Authentication**: NextAuth.js 5
- **Validation**: Zod, React Hook Form
- **File Upload**: Cloudinary
- **Deployment**: Vercel-Ready

---

## 📦 Project Structure

```
bmpm-careers/
├── app/                      # Next.js App Router
│   ├── layout.tsx           # Root layout
│   ├── page.tsx             # Homepage
│   ├── jobs/                # Job listing & detail
│   ├── login/               # Authentication pages
│   ├── register/
│   ├── dashboard/           # Candidate dashboard
│   ├── recruiter/           # Recruiter dashboard
│   ├── admin/               # Admin dashboard
│   ├── api/                 # API routes
│   │   ├── auth/
│   │   ├── jobs/
│   │   └── applications/
│   └── globals.css
├── components/              # Reusable React components
│   ├── Navbar.tsx
│   ├── Footer.tsx
│   ├── Hero.tsx
│   ├── JobCard.tsx
│   └── ApplyButton.tsx
├── lib/                     # Utilities & helpers
│   ├── auth.ts             # NextAuth config
│   ├── db.ts               # Prisma client
│   └── utils.ts            # Helper functions
├── prisma/
│   ├── schema.prisma       # Database schema
│   └── seed.js             # Demo data
├── middleware.ts           # NextAuth middleware
├── tailwind.config.ts      # Tailwind configuration
├── tsconfig.json           # TypeScript config
├── package.json
├── .env.example
├── DEPLOYMENT.md           # Deployment guide
└── README.md               # This file
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL 14+
- npm/yarn

### 1. Clone & Install
```bash
git clone <repo>
cd bmpm-careers
npm install
```

### 2. Setup Database
```bash
# Create .env.local
cp .env.example .env.local

# Edit .env.local dengan konfigurasi database Anda
# Jalankan migrations
npm run db:push

# Load demo data (optional)
npm run db:seed
```

### 3. Run Development Server
```bash
npm run dev
```

Akses: `http://localhost:3000`

---

## 📚 Demo Accounts

Setelah menjalankan `npm run db:seed`:

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@bmpm.com | admin123 |
| Recruiter | recruiter1@bmpm.com | recruiter123 |
| Candidate | ahmad.wijaya@email.com | candidate123 |

---

## 📖 Documentation

- **[Deployment Guide](./DEPLOYMENT.md)** - Setup production deployment
- **[Database Schema](./prisma/schema.prisma)** - Database structure
- **[API Endpoints](./app/api)** - Available API routes

---

## 🔐 Environment Variables

Required `.env.local`:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/bmpm_careers"

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key"

# Cloudinary (optional)
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME="your-cloud"
CLOUDINARY_API_KEY="your-key"
CLOUDINARY_API_SECRET="your-secret"

# App
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

---

## 🎨 Color Scheme

**Corporate Green Theme** (Startup HR Style):
- **Primary**: #15803D (Dark Green)
- **Secondary**: #16A34A (Medium Green)
- **Light**: #F0FDF4 (Light Green)
- **Text**: #111827 (Dark Gray)

---

## 📱 Responsive Design

✅ Mobile-first approach
✅ Desktop optimization
✅ Tablet support
✅ All screen sizes covered

---

## 🔄 Database Schema

Key Tables:
- `User` - All users (candidates, recruiters, admins)
- `CandidateProfile` - Candidate information
- `Job` - Job listings
- `Application` - Job applications
- `Education` - Candidate education
- `Experience` - Work experience
- `Skill` - Technical/soft skills
- `Notification` - System notifications

---

## 🚢 Deployment

### Vercel (Recommended)
```bash
npm run build
vercel deploy
```

### Docker (Optional)
```bash
docker build -t bmpm-careers .
docker run -p 3000:3000 bmpm-careers
```

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed instructions.

---

## 🧪 Testing

Demo data includes:
- 1 Admin user
- 2 Recruiter users
- 2 Candidate users
- 3 Active job listings
- Sample applications & notifications

---

## 📊 Performance

- ⚡ Next.js 15 with App Router
- 📦 Optimized code splitting
- 🖼️ Image optimization
- 🗄️ Database query optimization
- 🔄 Caching strategies

---

## 🔒 Security Features

✅ Password hashing (bcryptjs)
✅ Role-based middleware
✅ CSRF protection (NextAuth)
✅ Input validation (Zod)
✅ Secure session management
✅ Protected API routes

---

## 📝 License

Proprietary - PT Buana Megah Paper Mills

---

## 👥 Team

Built with ❤️ for BMPM

- Development: Full Stack Team
- Design: UI/UX Team
- PM: HR Department

---

## 📞 Support

- 📧 Email: dev@bmpm.com
- 🐛 Issues: GitHub Issues
- 📞 Phone: +62-123-4567-890
- 🏢 Office: Jl. Industri No. 123, Surabaya

---

## 🎯 Roadmap

- [ ] Email notifications integration
- [ ] Video interview module
- [ ] AI resume screening
- [ ] Multi-language support
- [ ] Mobile app (React Native)
- [ ] Advanced analytics dashboard
- [ ] Integration with HRIS

---

**Version**: 1.0.0  
**Status**: Production Ready  
**Last Updated**: 2024

---

## 📄 Files Generated

Complete project with:
- ✅ Full TypeScript codebase
- ✅ Responsive UI components
- ✅ Database schema & migrations
- ✅ Authentication system
- ✅ API endpoints
- ✅ Deployment guide
- ✅ Demo data seeding

**Ready for immediate deployment!** 🚀
