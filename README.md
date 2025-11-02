# Smart Shopee - Mobile-First Reseller Platform

A modern, mobile-first website for resellers to browse, download, copy, and share trending products daily. Built with Next.js, Supabase, and Tailwind CSS.

## 🚀 Features

- **User Authentication** - Email/Password login via Supabase Auth
- **Product Browsing** - Browse latest products with category filtering
- **Save Products** - Bookmark favorite products
- **Download Images** - Download product images directly
- **Copy Captions** - Copy product descriptions to clipboard
- **WhatsApp Share** - Share products on WhatsApp instantly
- **Admin Dashboard** - Easy product management (CRUD operations)
- **Image Upload** - Upload product images to Supabase Storage
- **Real-time Updates** - Products update instantly for all users
- **Mobile-First Design** - Optimized for 360-430px screens

## 🛠️ Tech Stack

- **Frontend**: Next.js 14 (App Router, TypeScript)
- **Styling**: Tailwind CSS + Framer Motion
- **Backend**: Supabase (Database, Auth, Storage)
- **Hosting**: Netlify

## 📋 Prerequisites

- Node.js 18+ and npm
- Supabase account and project
- Netlify account (for deployment)

## 🔧 Setup Instructions

### 1. Clone and Install

```bash
npm install
```

### 2. Supabase Setup

#### Create Supabase Project

1. Go to [supabase.com](https://supabase.com) and create a new project
2. Note your project URL and anon key

#### Create Database Tables

Run these SQL queries in your Supabase SQL Editor:

```sql
-- Products table
CREATE TABLE products (
  id BIGSERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT NOT NULL,
  price NUMERIC NOT NULL,
  image_url TEXT NOT NULL,
  category TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc'::text, NOW()) NOT NULL,
  trending BOOLEAN DEFAULT FALSE
);

-- Favorites table
CREATE TABLE favorites (
  id BIGSERIAL PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  product_id BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc'::text, NOW()) NOT NULL,
  UNIQUE(user_id, product_id)
);

-- Profiles table (for admin role)
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  role TEXT DEFAULT 'user',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc'::text, NOW()) NOT NULL
);

-- Enable Row Level Security
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
ALTER TABLE favorites ENABLE ROW LEVEL SECURITY;
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- RLS Policies for products (public read, admin write)
CREATE POLICY "Products are viewable by everyone" ON products
  FOR SELECT USING (true);

CREATE POLICY "Products are insertable by admins" ON products
  FOR INSERT WITH CHECK (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE profiles.id = auth.uid() AND profiles.role = 'admin'
    )
  );

CREATE POLICY "Products are updatable by admins" ON products
  FOR UPDATE USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE profiles.id = auth.uid() AND profiles.role = 'admin'
    )
  );

CREATE POLICY "Products are deletable by admins" ON products
  FOR DELETE USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE profiles.id = auth.uid() AND profiles.role = 'admin'
    )
  );

-- RLS Policies for favorites
CREATE POLICY "Users can view their own favorites" ON favorites
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert their own favorites" ON favorites
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete their own favorites" ON favorites
  FOR DELETE USING (auth.uid() = user_id);

-- RLS Policies for profiles
CREATE POLICY "Users can view their own profile" ON profiles
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can insert their own profile" ON profiles
  FOR INSERT WITH CHECK (auth.uid() = id);

CREATE POLICY "Users can update their own profile" ON profiles
  FOR UPDATE USING (auth.uid() = id);
```

#### Create Storage Bucket

1. Go to Storage in Supabase dashboard
2. Create a new bucket named `products`
3. Set it to **Public**
4. Add policy to allow authenticated uploads (or public reads):

```sql
-- Storage policy (run in SQL Editor)
CREATE POLICY "Public Access" ON storage.objects
  FOR SELECT USING (bucket_id = 'products');

CREATE POLICY "Authenticated users can upload" ON storage.objects
  FOR INSERT WITH CHECK (bucket_id = 'products' AND auth.role() = 'authenticated');

CREATE POLICY "Admins can delete" ON storage.objects
  FOR DELETE USING (bucket_id = 'products');
```

#### Create Admin User

After signing up, run this SQL to make a user admin:

```sql
UPDATE profiles SET role = 'admin' WHERE id = 'user-uuid-here';
```

Or use the Supabase dashboard to manually update the profiles table.

### 3. Environment Variables

1. Copy `.env.local.example` to `.env.local`
2. Fill in your Supabase credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

### 4. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## 📱 Pages

- `/` - Root (redirects based on auth state)
- `/login` - Login page
- `/signup` - Signup page
- `/home` - Product browsing (users)
- `/product/[id]` - Product details
- `/saved` - Saved products
- `/admin` - Admin dashboard (admin only)

## 🎨 Design

- **Primary Color**: #00B894 (Green)
- **Background**: #FFFFFF (White)
- **Text**: #222222 (Dark Gray)
- **Accent**: #F5F5F5 (Light Gray)
- **Font**: Poppins / Inter
- **Mobile-First**: Optimized for 360-430px width

## 🚀 Deployment (Netlify)

### Build Settings

- **Build Command**: `npm run build`
- **Publish Directory**: `.next` (or use Netlify's Next.js plugin)

### Environment Variables

Add these in Netlify dashboard:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

### Deploy

1. Connect your GitHub repository to Netlify
2. Add environment variables
3. Deploy! Netlify will auto-detect Next.js

**Note**: For static export, update `next.config.js` to use `output: 'export'`, but this won't work with API routes. For full SSR, use Netlify's Next.js runtime.

## 📝 Usage

1. **Sign Up** - Create an account
2. **Browse** - View latest products on home page
3. **Filter** - Use category chips to filter products
4. **Save** - Click heart icon to save favorites
5. **Actions** - Download, copy caption, or share on WhatsApp
6. **Admin** - Login as admin to manage products

## 🛡️ Security

- Row Level Security (RLS) enabled on all tables
- Admin-only access to product management
- User-specific favorites access
- Secure image uploads via Supabase Storage

## 📄 License

MIT

