# Smart Shopee - Setup Guide

## Quick Start Guide

Follow these steps to get Smart Shopee up and running:

### Step 1: Install Dependencies

```bash
npm install
```

### Step 2: Set Up Supabase

1. **Create Supabase Project**
   - Go to [supabase.com](https://supabase.com)
   - Create a new project
   - Wait for the project to be ready (2-3 minutes)

2. **Get Your Credentials**
   - Go to Project Settings > API
   - Copy your Project URL and anon/public key

3. **Set Up Database**
   - Go to SQL Editor in Supabase dashboard
   - Copy and paste the contents of `supabase-setup.sql`
   - Click "Run" to execute all the SQL commands
   - This creates:
     - `products` table
     - `favorites` table
     - `profiles` table
     - Row Level Security (RLS) policies
     - Auto-profile creation trigger

4. **Create Storage Bucket**
   - Go to Storage in Supabase dashboard
   - Click "New bucket"
   - Name: `products`
   - Set to **Public**
   - Click "Create bucket"

5. **Set Up Storage Policies**
   - Go to Storage > Policies
   - For the `products` bucket, create these policies:
   
   **Policy 1: Public Read**
   ```sql
   CREATE POLICY "Public Access" ON storage.objects
     FOR SELECT USING (bucket_id = 'products');
   ```
   
   **Policy 2: Authenticated Upload**
   ```sql
   CREATE POLICY "Authenticated users can upload" ON storage.objects
     FOR INSERT WITH CHECK (bucket_id = 'products' AND auth.role() = 'authenticated');
   ```
   
   **Policy 3: Admin Delete**
   ```sql
   CREATE POLICY "Admins can delete" ON storage.objects
     FOR DELETE USING (
       bucket_id = 'products' AND
       EXISTS (
         SELECT 1 FROM profiles
         WHERE profiles.id = auth.uid() AND profiles.role = 'admin'
       )
     );
   ```

### Step 3: Configure Environment Variables

1. Create `.env.local` file in the root directory:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
```

Replace with your actual Supabase credentials.

### Step 4: Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

### Step 5: Create Admin User

1. Sign up a new account through the `/signup` page
2. Note the user ID from Supabase dashboard (Authentication > Users)
3. Run this SQL in Supabase SQL Editor:

```sql
UPDATE profiles SET role = 'admin' WHERE id = 'your-user-id-here';
```

Or manually update in the `profiles` table:
- Go to Table Editor > profiles
- Find your user ID
- Change `role` from `user` to `admin`

### Step 6: Test the Application

1. **As Regular User:**
   - Sign up / Login
   - Browse products on `/home`
   - Filter by categories
   - Save products
   - Download images
   - Copy captions
   - Share on WhatsApp

2. **As Admin:**
   - Login with admin account
   - Should redirect to `/admin`
   - Add new products
   - Edit existing products
   - Delete products

## Deployment to Netlify

### Option 1: Automatic Deployment (Recommended)

1. Push your code to GitHub
2. Go to [netlify.com](https://netlify.com)
3. Click "New site from Git"
4. Connect your GitHub repository
5. Netlify will auto-detect Next.js
6. Add environment variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
7. Click "Deploy site"

### Option 2: Manual Deployment

1. Build the project:
   ```bash
   npm run build
   ```

2. Deploy the `.next` folder to Netlify

## Troubleshooting

### Images not loading
- Check Supabase Storage bucket is public
- Verify storage policies are set correctly
- Check image URLs in database

### Admin access denied
- Verify user has `role = 'admin'` in profiles table
- Check RLS policies are set correctly

### Authentication not working
- Verify environment variables are set correctly
- Check Supabase project is active
- Verify auth settings in Supabase dashboard

### Build errors
- Make sure all dependencies are installed: `npm install`
- Check Node.js version (should be 18+)
- Clear `.next` folder and rebuild

## Project Structure

```
smart-shopee/
├── app/
│   ├── admin/          # Admin dashboard
│   ├── home/           # Product browsing
│   ├── login/          # Login page
│   ├── product/[id]/   # Product details
│   ├── saved/          # Saved products
│   ├── signup/         # Signup page
│   ├── globals.css     # Global styles
│   ├── layout.tsx      # Root layout
│   └── page.tsx        # Root page (redirects)
├── components/
│   ├── AdminAddProduct.tsx
│   ├── AdminEditProductModal.tsx
│   ├── AdminManageProducts.tsx
│   ├── Navbar.tsx
│   └── ProductCard.tsx
├── utils/
│   ├── auth.ts         # Auth utilities
│   └── supabase/       # Supabase clients
├── types/
│   └── database.ts     # TypeScript types
├── middleware.ts       # Supabase auth middleware
├── supabase-setup.sql  # Database setup
└── package.json
```

## Next Steps

- Customize colors in `tailwind.config.ts`
- Add more product categories
- Configure email templates in Supabase
- Set up custom domain in Netlify
- Add analytics tracking
- Implement search functionality enhancements

## Support

For issues or questions:
1. Check Supabase documentation
2. Check Next.js documentation
3. Review error messages in browser console
4. Check Supabase logs in dashboard

