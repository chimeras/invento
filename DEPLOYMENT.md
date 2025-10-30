# Deployment Guide - ERP System

## Prerequisites

Before deploying, ensure you have:
- Supabase project set up with all tables and RLS policies
- Environment variables configured
- Application built successfully

## Supabase Backend Setup

Your Supabase backend is already configured with:

### Database Tables (18 tables)
All tables are created with proper schemas, relationships, and RLS policies.

### Authentication
- Email/password authentication enabled
- Automatic profile creation on user signup
- Role-based access control

### Storage Buckets
- `product-images`: For product images (5MB limit, public access)
- `documents`: For invoices and receipts (10MB limit, public access)

### Database Functions
- `handle_new_user()`: Auto-creates user profiles
- `generate_quotation_number()`: Auto-generates quotation numbers
- `generate_invoice_number()`: Auto-generates invoice numbers
- `generate_order_number()`: Auto-generates order numbers
- `generate_po_number()`: Auto-generates purchase order numbers
- `generate_expense_number()`: Auto-generates expense numbers
- `generate_payment_number()`: Auto-generates payment numbers
- `generate_transaction_number()`: Auto-generates transaction numbers

## Deployment Options

### Option 1: Vercel (Recommended)

Vercel is the easiest platform for deploying Next.js applications.

#### Steps:

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin your-repo-url
   git push -u origin main
   ```

2. **Deploy on Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "Import Project"
   - Select your GitHub repository
   - Configure environment variables:
     - `NEXT_PUBLIC_SUPABASE_URL`: https://sbppcbphvjedpnkgysec.supabase.co
     - `NEXT_PUBLIC_SUPABASE_ANON_KEY`: your-anon-key
   - Click "Deploy"

3. **Post-Deployment**
   - Your app will be available at `your-app.vercel.app`
   - Configure custom domain if needed
   - Enable analytics in Vercel dashboard

### Option 2: Netlify

1. **Build the application**
   ```bash
   pnpm build
   ```

2. **Deploy to Netlify**
   - Install Netlify CLI: `npm install -g netlify-cli`
   - Run: `netlify deploy --prod`
   - Follow the prompts

3. **Configure Environment Variables**
   - Go to Netlify dashboard
   - Navigate to Site settings > Environment variables
   - Add your Supabase credentials

### Option 3: Self-Hosted (VPS/Dedicated Server)

#### Using PM2

1. **Install dependencies**
   ```bash
   pnpm install
   ```

2. **Build the application**
   ```bash
   pnpm build
   ```

3. **Install PM2**
   ```bash
   npm install -g pm2
   ```

4. **Create ecosystem file** (`ecosystem.config.js`):
   ```javascript
   module.exports = {
     apps: [{
       name: 'erp-system',
       script: 'node_modules/next/dist/bin/next',
       args: 'start -p 3000',
       env: {
         NODE_ENV: 'production',
         NEXT_PUBLIC_SUPABASE_URL: 'https://sbppcbphvjedpnkgysec.supabase.co',
         NEXT_PUBLIC_SUPABASE_ANON_KEY: 'your-anon-key'
       }
     }]
   };
   ```

5. **Start with PM2**
   ```bash
   pm2 start ecosystem.config.js
   pm2 save
   pm2 startup
   ```

6. **Configure Nginx** (optional, for reverse proxy):
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;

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

### Option 4: Docker

1. **Create Dockerfile**:
   ```dockerfile
   FROM node:20-alpine AS base

   FROM base AS deps
   RUN apk add --no-cache libc6-compat
   WORKDIR /app
   COPY package.json pnpm-lock.yaml* ./
   RUN corepack enable pnpm && pnpm install --frozen-lockfile

   FROM base AS builder
   WORKDIR /app
   COPY --from=deps /app/node_modules ./node_modules
   COPY . .
   ENV NEXT_TELEMETRY_DISABLED 1
   RUN corepack enable pnpm && pnpm build

   FROM base AS runner
   WORKDIR /app
   ENV NODE_ENV production
   ENV NEXT_TELEMETRY_DISABLED 1
   RUN addgroup --system --gid 1001 nodejs
   RUN adduser --system --uid 1001 nextjs
   COPY --from=builder /app/public ./public
   COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
   COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
   USER nextjs
   EXPOSE 3000
   ENV PORT 3000
   CMD ["node", "server.js"]
   ```

2. **Build and run**:
   ```bash
   docker build -t erp-system .
   docker run -p 3000:3000 -e NEXT_PUBLIC_SUPABASE_URL=your-url -e NEXT_PUBLIC_SUPABASE_ANON_KEY=your-key erp-system
   ```

## Post-Deployment Checklist

- [ ] Verify authentication works (login/signup)
- [ ] Test creating products, customers, suppliers
- [ ] Check dashboard loads with KPIs
- [ ] Verify inventory tracking works
- [ ] Test invoice and quotation generation
- [ ] Confirm all navigation links work
- [ ] Check responsive design on mobile
- [ ] Verify file upload works (if implemented)
- [ ] Test database queries and loading times
- [ ] Review browser console for errors

## Environment Variables

Required environment variables:

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://sbppcbphvjedpnkgysec.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## Database Migrations

If you need to update the database schema:

1. Create a new migration in Supabase dashboard
2. Test in staging environment first
3. Apply to production
4. Update application code if needed

## Monitoring

### Application Monitoring

- Use Vercel Analytics (if on Vercel)
- Set up error tracking (Sentry, LogRocket)
- Monitor API response times
- Track user engagement

### Database Monitoring

- Use Supabase dashboard for:
  - Query performance
  - Database size
  - Connection count
  - Error logs

## Backup Strategy

### Database Backups

Supabase provides automatic backups:
- Daily backups (retained for 7 days on free tier)
- Point-in-time recovery (on paid plans)

### Manual Backup

```bash
# Export data using Supabase CLI
supabase db dump -f backup.sql
```

## Security Checklist

- [ ] RLS policies enabled on all tables
- [ ] Environment variables not exposed in frontend
- [ ] HTTPS enabled (automatic on Vercel/Netlify)
- [ ] Supabase service role key kept secure
- [ ] Regular security updates applied
- [ ] User input sanitized
- [ ] SQL injection prevention (using Supabase client)
- [ ] XSS protection enabled

## Performance Optimization

### Frontend
- Enable Next.js Image Optimization
- Use React.memo for heavy components
- Implement pagination for large datasets
- Use Suspense for loading states
- Enable compression in production

### Backend
- Add database indexes for frequently queried columns
- Use connection pooling (enabled by default in Supabase)
- Optimize complex queries
- Cache frequently accessed data

## Scaling

As your application grows:

1. **Database**: Upgrade Supabase plan for more resources
2. **Frontend**: Vercel automatically scales
3. **CDN**: Use Vercel Edge Network or Cloudflare
4. **Caching**: Implement Redis for session/data caching
5. **Load Balancing**: Set up if self-hosting

## Troubleshooting

### Common Deployment Issues

1. **Build Fails**
   - Check Node.js version (20+ required)
   - Clear `.next` folder and rebuild
   - Verify all dependencies are installed

2. **Database Connection Error**
   - Verify environment variables are set
   - Check Supabase URL and keys
   - Confirm RLS policies don't block access

3. **Authentication Issues**
   - Verify email provider configured in Supabase
   - Check redirect URLs in Supabase settings
   - Confirm RLS policies on profiles table

4. **500 Errors**
   - Check server logs
   - Verify database queries
   - Review Supabase error logs

## Maintenance

### Regular Tasks

- **Weekly**: Review error logs and user feedback
- **Monthly**: Update dependencies, review performance metrics
- **Quarterly**: Audit security, optimize database
- **Yearly**: Review and update backup strategy

### Updates

To update the application:

```bash
# Update dependencies
pnpm update

# Test locally
pnpm dev

# Build and test
pnpm build
pnpm start

# Deploy
git push origin main
```

## Support & Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Supabase Documentation](https://supabase.com/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Vercel Deployment Docs](https://vercel.com/docs)

## Cost Considerations

### Supabase (Current Free Tier)
- Database: 500MB included
- Storage: 1GB included
- Bandwidth: 2GB included
- Auth: Unlimited users

### Vercel (Free Tier)
- Bandwidth: 100GB
- Builds: 6000 minutes/month
- Serverless function executions: 100GB-hours

For production use, consider upgrading to paid plans as needed.

## Conclusion

Your ERP system is production-ready and can handle real business operations. The combination of Next.js and Supabase provides a scalable, secure, and maintainable solution for inventory and invoicing management.

For questions or issues, refer to the README.md file and official documentation of the technologies used.
