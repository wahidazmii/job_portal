// DEPLOYMENT.md
# BMPM Careers Portal - Deployment Guide

## 📋 Pre-requisites

- Node.js 18+ (untuk development)
- PostgreSQL 14+
- npm atau yarn
- Git
- Cloudinary Account (untuk upload file)
- Vercel Account (optional, untuk hosting)

---

## 🚀 Local Development Setup

### 1. Clone Repository
```bash
git clone <repository-url>
cd bmpm-careers
```

### 2. Install Dependencies
```bash
npm install
# atau
yarn install
```

### 3. Setup Database

#### Create PostgreSQL Database
```bash
# Buat database
createdb bmpm_careers

# Atau gunakan GUI seperti pgAdmin
```

### 4. Configure Environment Variables
```bash
# Copy file template
cp .env.example .env.local

# Edit .env.local dan sesuaikan dengan konfigurasi Anda:
```

**.env.local** - Complete Configuration:
```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/bmpm_careers"

# NextAuth Configuration
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="generate-with: openssl rand -base64 32"

# Cloudinary (Optional - untuk file upload)
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"
NEXT_PUBLIC_CLOUDINARY_PRESET="your-upload-preset"

# App Settings
NEXT_PUBLIC_APP_URL="http://localhost:3000"
NEXT_PUBLIC_COMPANY_NAME="PT Buana Megah Paper Mills"
```

### 5. Generate NextAuth Secret
```bash
openssl rand -base64 32
```

### 6. Database Setup with Prisma
```bash
# Push schema to database
npm run db:push

# Seed demo data (optional)
npm run db:seed

# View database GUI (optional)
npm run db:studio
```

### 7. Start Development Server
```bash
npm run dev
```

Akses pada: `http://localhost:3000`

---

## 📝 Demo Accounts (Setelah Seed)

### Admin Account
- Email: `admin@bmpm.com`
- Password: `admin123`
- Access: Admin Dashboard

### Recruiter Accounts
- Email: `recruiter1@bmpm.com` / `recruiter2@bmpm.com`
- Password: `recruiter123`
- Access: Recruiter Dashboard, Create/Edit Jobs

### Candidate Accounts
- Email: `ahmad.wijaya@email.com` / `dewi.lestari@email.com`
- Password: `candidate123`
- Access: Apply Jobs, Track Applications

---

## 🔧 Development Commands

```bash
# Start dev server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Lint code
npm run lint

# Database commands
npm run db:push      # Sync schema
npm run db:seed      # Load demo data
npm run db:studio    # Open Prisma Studio

# Format code (optional)
npm run format       # Needs prettier to be added
```

---

## 🌐 Deployment Guide

### Option 1: Deploy to Vercel (Recommended)

#### 1. Push Code to GitHub
```bash
git add .
git commit -m "Initial commit: BMPM Careers Portal"
git push origin main
```

#### 2. Connect to Vercel
1. Go to [vercel.com](https://vercel.com)
2. Sign up / Log in
3. Click "New Project"
4. Select your GitHub repository
5. Configure project settings

#### 3. Add Environment Variables in Vercel
Go to Project Settings → Environment Variables:

```
DATABASE_URL=postgresql://...
NEXTAUTH_URL=https://your-domain.com
NEXTAUTH_SECRET=<generated-secret>
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
NEXT_PUBLIC_APP_URL=https://your-domain.com
```

#### 4. Deploy Database
- Create PostgreSQL on [Vercel Postgres](https://vercel.com/docs/storage/vercel-postgres) OR
- Use external provider like [Railway](https://railway.app), [Supabase](https://supabase.com), or [PlanetScale](https://planetscale.com)

#### 5. Run Migrations
After deployment, run:
```bash
# From local or Vercel CLI
npm run db:push
npm run db:seed
```

#### 6. Deploy
```bash
# Vercel will auto-deploy on push to main
# Or manually:
vercel deploy --prod
```

---

### Option 2: Deploy to Your Own Server (Linux/Ubuntu)

#### 1. Setup Server
```bash
# SSH into your server
ssh user@your-server-ip

# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Install PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Install Nginx
sudo apt install -y nginx

# Install PM2 (process manager)
sudo npm install -g pm2
```

#### 2. Clone and Setup
```bash
# Clone repository
git clone <your-repo> /var/www/bmpm-careers
cd /var/www/bmpm-careers

# Install dependencies
npm install

# Copy and configure env
cp .env.example .env.local
nano .env.local  # Edit configuration
```

#### 3. Database Setup
```bash
# Connect to PostgreSQL
sudo -u postgres psql

# Create database
CREATE DATABASE bmpm_careers;
CREATE USER bmpm_user WITH PASSWORD 'secure_password';
ALTER ROLE bmpm_user SET client_encoding TO 'utf8';
ALTER ROLE bmpm_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE bmpm_user SET default_transaction_deferrable TO on;
ALTER ROLE bmpm_user SET default_transaction_read_only TO off;
GRANT ALL PRIVILEGES ON DATABASE bmpm_careers TO bmpm_user;

# Update connection string in .env.local:
DATABASE_URL="postgresql://bmpm_user:secure_password@localhost:5432/bmpm_careers"
```

#### 4. Build and Setup
```bash
npm run db:push
npm run db:seed
npm run build
```

#### 5. Setup PM2
```bash
pm2 start "npm start" --name "bmpm-careers"
pm2 startup
pm2 save
```

#### 6. Configure Nginx
```bash
sudo nano /etc/nginx/sites-available/bmpm-careers
```

Content:
```nginx
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/bmpm-careers /etc/nginx/sites-enabled/

# Test Nginx config
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx
```

#### 7. Setup SSL with Let's Encrypt
```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com -d www.your-domain.com
```

---

## ✅ Post-Deployment Checklist

- [ ] Database is connected and seeded
- [ ] All environment variables are set
- [ ] Authentication (NextAuth) is working
- [ ] File uploads (Cloudinary) configured
- [ ] Email notifications configured (if applicable)
- [ ] HTTPS/SSL is enabled
- [ ] Database backups scheduled
- [ ] Monitoring/logging configured
- [ ] Domain name pointing to server
- [ ] CORS settings configured

---

## 🔐 Security Best Practices

1. **Change Default Passwords**
   - Update seed data with different demo passwords
   - Or comment out/remove seed file in production

2. **Secure Secrets**
   ```bash
   # Generate strong NEXTAUTH_SECRET
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```

3. **Database Security**
   - Enable SSL connections
   - Use strong passwords
   - Restrict database IP access

4. **API Security**
   - Enable rate limiting
   - Validate all inputs with Zod
   - Use CORS appropriately

5. **File Uploads**
   - Set file size limits
   - Validate file types
   - Use virus scanning

6. **Regular Updates**
   ```bash
   npm update
   npm audit fix
   ```

---

## 📊 Monitoring & Maintenance

### Database Backups
```bash
# Backup database
pg_dump bmpm_careers > backup.sql

# Restore
psql bmpm_careers < backup.sql
```

### Logs
```bash
# PM2 logs
pm2 logs bmpm-careers

# Nginx logs
sudo tail -f /var/log/nginx/error.log
```

### Performance Monitoring
- Use Vercel Analytics (if on Vercel)
- Monitor database query performance
- Setup uptime monitoring

---

## 🐛 Troubleshooting

### Database Connection Error
```bash
# Check PostgreSQL is running
sudo systemctl status postgresql

# Test connection
psql -U bmpm_user -d bmpm_careers
```

### Build Errors
```bash
# Clear cache and reinstall
rm -rf .next node_modules
npm install
npm run build
```

### Environment Variables Not Loaded
- Verify .env.local file exists
- Check for typos in variable names
- Restart dev server: `npm run dev`

### Deployment Issues
- Check build logs in Vercel/server
- Verify all environment variables are set
- Check database connection string
- Review NEXTAUTH_URL matches your domain

---

## 📚 Useful Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs/)
- [NextAuth.js Documentation](https://next-auth.js.org/)
- [Vercel Deployment](https://vercel.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

---

## 🆘 Support & Contact

For issues or questions:
- Create GitHub Issues
- Email: dev@bmpm.com
- Documentation: /docs

---

**Last Updated:** 2024
**Version:** 1.0.0
