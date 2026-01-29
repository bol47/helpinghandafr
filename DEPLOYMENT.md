# Deployment Guide for Helping Hands South Sudan Website

This guide covers multiple hosting options for your Next.js website.

---

## 🚀 Option 1: Vercel (Recommended - Easiest)

**Best for:** Quick deployment, automatic updates, free SSL

### Steps:
1. Click the **"Publish"** button in the Softgen interface
2. Connect your GitHub account
3. Deploy with one click
4. Your site will be live at: `https://your-project.vercel.app`
5. Add custom domain: `helpinghandssd.org` in Vercel dashboard

**Advantages:**
- ✅ Free tier available
- ✅ Automatic SSL certificates
- ✅ Global CDN
- ✅ Automatic deployments on code changes
- ✅ Zero configuration needed

---

## 🏠 Option 2: Hostinger Deployment

### A. For Shared/WordPress Hosting (Static Export)

**Requirements:** Any Hostinger plan with file upload capability

#### Step 1: Build Static Files
```bash
npm run build
npm run export
```

This creates an `out/` folder with all your static files.

#### Step 2: Upload to Hostinger
1. Login to Hostinger control panel
2. Go to **File Manager**
3. Navigate to `public_html/` folder
4. Upload all files from the `out/` folder
5. Your site will be live at your domain

**Note:** Static export has limitations:
- No server-side features
- No API routes
- Images need to be optimized manually

### B. For VPS/Cloud Hosting (Full Next.js)

**Requirements:** Hostinger VPS or Cloud hosting with Node.js support

#### Step 1: Connect via SSH
```bash
ssh root@your-hostinger-ip
```

#### Step 2: Install Node.js (if not installed)
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

#### Step 3: Install PM2 (Process Manager)
```bash
npm install -g pm2
```

#### Step 4: Upload Your Project
```bash
# Option A: Using Git
git clone https://github.com/your-username/helpinghandssd.git
cd helpinghandssd

# Option B: Using SCP from your computer
scp -r /path/to/project root@your-ip:/var/www/helpinghandssd
```

#### Step 5: Install Dependencies & Build
```bash
npm install
npm run build
```

#### Step 6: Start the Application
```bash
# Start with PM2
pm2 start npm --name "helpinghandssd" -- start

# Make it restart on server reboot
pm2 startup
pm2 save
```

#### Step 7: Configure Nginx (Reverse Proxy)
```bash
sudo nano /etc/nginx/sites-available/helpinghandssd
```

Add this configuration:
```nginx
server {
    listen 80;
    server_name helpinghandssd.org www.helpinghandssd.org;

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

Enable the site:
```bash
sudo ln -s /etc/nginx/sites-available/helpinghandssd /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

#### Step 8: Install SSL Certificate (Free)
```bash
sudo apt-get install certbot python3-certbot-nginx
sudo certbot --nginx -d helpinghandssd.org -d www.helpinghandssd.org
```

---

## 🌊 Option 3: Netlify

### Steps:
1. Push your code to GitHub
2. Go to [netlify.com](https://netlify.com)
3. Click "New site from Git"
4. Connect your GitHub repository
5. Build settings:
   - Build command: `npm run build`
   - Publish directory: `.next`
6. Deploy!

Add custom domain in Netlify dashboard.

---

## 🐳 Option 4: Docker Deployment (Advanced)

Create a `Dockerfile`:
```dockerfile
FROM node:18-alpine AS base

FROM base AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV production
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static

EXPOSE 3000
CMD ["node", "server.js"]
```

Build and run:
```bash
docker build -t helpinghandssd .
docker run -p 3000:3000 helpinghandssd
```

---

## 📋 Pre-Deployment Checklist

Before deploying to any platform:

- [ ] Update all content (replace placeholder text/images)
- [ ] Test all navigation links
- [ ] Verify contact form functionality
- [ ] Check mobile responsiveness
- [ ] Optimize images for web
- [ ] Set up analytics (Google Analytics, etc.)
- [ ] Configure SEO metadata
- [ ] Test in multiple browsers
- [ ] Set up error monitoring (optional)

---

## 🔧 Environment Variables

If you connect a backend later, create a `.env.local` file:

```env
# Database (if using Supabase)
NEXT_PUBLIC_SUPABASE_URL=your-supabase-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key

# Email (if using email service)
SMTP_HOST=smtp.gmail.com
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-password
```

**Important:** Never commit `.env.local` to Git!

---

## 📞 Need Help?

**Common Issues:**

1. **"Module not found" errors**
   - Run: `npm install`

2. **Port 3000 already in use**
   - Change port: `PORT=3001 npm start`

3. **Images not loading**
   - Check image paths in `public/` folder
   - Verify Next.js Image component usage

4. **Styles not applying**
   - Run: `npm run build` again
   - Clear browser cache

---

## 🎯 Recommended Approach

**For beginners:** Use Vercel (Option 1) - it's the easiest and most reliable

**For Hostinger users:** 
- Shared hosting → Use static export (Option 2A)
- VPS hosting → Use full Next.js setup (Option 2B)

**For developers:** Use Docker or VPS for full control

---

Your website is ready to deploy! Choose the option that best fits your needs and budget. 🚀