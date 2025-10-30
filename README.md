# ERP System - Inventory & Invoicing Application

A comprehensive business management application built with Next.js 14 and Supabase for inventory tracking, invoicing, sales management, purchase orders, and accounting.

## Features

### Core Modules

1. **Dashboard**
   - Real-time KPIs (Revenue, Orders, Low Stock, Customers)
   - Sales vs Expenses chart
   - Product distribution visualization
   - Quick action cards

2. **Inventory Management**
   - Product catalog with SKU system
   - Multi-warehouse support
   - Real-time stock tracking
   - Low stock alerts
   - Stock movement history

3. **Sales Module**
   - Customer management
   - Quotation system
   - Invoice generation
   - Sales order tracking
   - Sales reporting

4. **Purchase Module**
   - Supplier management
   - Purchase order system
   - Expense tracking
   - Purchase reporting

5. **Accounting Module**
   - Payment management
   - Cash flow tracking
   - Financial reporting
   - Expense categorization

## Tech Stack

- **Frontend**: Next.js 14 (App Router), TypeScript, Tailwind CSS
- **Backend**: Supabase (PostgreSQL, Authentication, Storage)
- **Charts**: Recharts
- **Icons**: Lucide React
- **Styling**: Tailwind CSS with Poppins font

## Database Schema

The application uses 18 tables:
- `profiles` - User profiles with roles
- `customers` - Customer information
- `suppliers` - Supplier information
- `products` - Product catalog
- `warehouses` - Warehouse locations
- `stock` - Stock levels by warehouse
- `stock_movements` - Stock movement history
- `quotations` & `quotation_items` - Sales quotations
- `invoices` & `invoice_items` - Sales invoices
- `orders` & `order_items` - Sales orders
- `purchase_orders` & `purchase_order_items` - Purchase orders
- `expenses` - Business expenses
- `payments` - Payment transactions
- `cash_flow` - Cash flow tracking

## Prerequisites

- Node.js 20+ (required for Next.js 16)
- pnpm (or npm/yarn)
- Supabase account

## Environment Setup

1. Clone the repository
2. Install dependencies:
   ```bash
   cd erp-system
   pnpm install
   ```

3. Create `.env.local` file:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

## Database Setup

The database is already configured in Supabase with:
- All tables created with proper schema
- Row Level Security (RLS) policies enabled
- Database triggers for auto-updating timestamps
- Helper functions for generating unique numbers
- Storage buckets for product images and documents

### Storage Buckets
- `product-images` - For product images (5MB limit)
- `documents` - For invoices, receipts, etc. (10MB limit)

## Development

Run the development server:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Building for Production

```bash
pnpm build
pnpm start
```

## Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed deployment instructions.

### Quick Deploy to Vercel

1. Push to GitHub
2. Import project in Vercel
3. Add environment variables
4. Deploy

## Usage Guide

### First Time Setup

1. **Create Account**: Visit the signup page and create your account
2. **Add Warehouses**: Go to Dashboard > Warehouses and add your warehouse locations
3. **Add Products**: Navigate to Dashboard > Products and add your product catalog
4. **Add Customers/Suppliers**: Add your business contacts
5. **Start Operations**: Create quotations, invoices, and purchase orders

### Key Features

**Product Management**
- Add products with SKU, pricing, and reorder levels
- Track purchase and selling prices
- Categorize products
- Set minimum stock levels

**Inventory Tracking**
- View real-time stock levels across warehouses
- Get low stock alerts
- Track stock movements
- Monitor product availability

**Sales Operations**
- Create quotations for customers
- Convert quotations to invoices
- Track sales orders
- Monitor payment status

**Purchase Operations**
- Create purchase orders for suppliers
- Track expenses
- Manage supplier information
- Monitor purchase history

**Financial Management**
- Track payments (incoming and outgoing)
- Monitor cash flow
- Generate financial reports
- View revenue and expense trends

## Authentication

The application uses Supabase Authentication with:
- Email/password authentication
- Protected routes
- Role-based access (admin/user)
- Automatic profile creation on signup

## Security

- Row Level Security (RLS) enabled on all tables
- Authentication required for all operations
- User-specific data access
- Secure file storage with public access buckets

## Project Structure

```
erp-system/
├── app/
│   ├── dashboard/           # Protected dashboard routes
│   │   ├── layout.tsx      # Dashboard layout with sidebar
│   │   ├── page.tsx        # Dashboard home with KPIs
│   │   ├── products/       # Product management
│   │   ├── customers/      # Customer management
│   │   ├── inventory/      # Stock tracking
│   │   ├── suppliers/      # Supplier management
│   │   ├── invoices/       # Invoice management
│   │   ├── orders/         # Sales orders
│   │   ├── purchase-orders/ # Purchase orders
│   │   ├── expenses/       # Expense tracking
│   │   ├── payments/       # Payment management
│   │   └── quotations/     # Quotation management
│   ├── signup/             # User registration
│   ├── layout.tsx          # Root layout
│   ├── page.tsx            # Login page
│   └── globals.css         # Global styles
├── components/
│   └── auth/               # Authentication components
├── lib/
│   ├── supabase.ts         # Supabase client
│   └── auth-context.tsx    # Authentication context
├── public/                 # Static assets
└── package.json            # Dependencies
```

## Troubleshooting

### Common Issues

1. **Build errors**: Ensure Node.js version is 20+
2. **Database errors**: Check Supabase credentials in `.env.local`
3. **Authentication issues**: Verify RLS policies are properly configured
4. **Missing data**: Ensure tables are created and populated

## Performance

The application is optimized for performance:
- Server-side rendering where applicable
- Client-side data caching
- Optimized database queries
- Lazy loading of components

## License

This project is provided as-is for business use.

## Credits

Built with:
- Next.js 14
- Supabase
- Tailwind CSS
- Recharts
- Lucide Icons
