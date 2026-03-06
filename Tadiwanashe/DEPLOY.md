# Deploy to tadiwanashe.com

## Option A: Deploy with Vercel (recommended)

### 1. Push your site to GitHub

1. Create a new repository at [github.com/new](https://github.com/new) (e.g. `tadiwanashe`).
2. In your project folder, run:

   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

   Replace `YOUR_USERNAME` and `YOUR_REPO` with your GitHub username and repo name.

### 2. Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in (use “Continue with GitHub”).
2. Click **Add New…** → **Project**.
3. Import your GitHub repository.
4. Leave settings as default (root directory: `.`, no build command).
5. Click **Deploy**. You’ll get a URL like `your-project.vercel.app`.

### 3. Use your domain tadiwanashe.com

**You must own the domain tadiwanashe.com** (buy it from Namecheap, Google Domains, Cloudflare, etc. if you don’t).

1. In the Vercel dashboard, open your project.
2. Go to **Settings** → **Domains**.
3. Enter `tadiwanashe.com` and also `www.tadiwanashe.com` if you want both.
4. Click **Add**. Vercel will show DNS records.
5. In your **domain registrar** (where you bought the domain), open DNS settings and add the records Vercel shows, for example:
   - **A** record: `76.76.21.21` (or the IP Vercel gives you).
   - **CNAME** for `www`: `cname.vercel-dns.com` (or the CNAME Vercel gives you).
6. Wait for DNS to propagate (often 5–60 minutes). Vercel will then issue SSL and your site will be live at **https://tadiwanashe.com**.

---

## Option B: Deploy with Netlify

1. Go to [netlify.com](https://netlify.com) and sign in.
2. Drag and drop your **Tadiwanashe** folder (the one containing `index.html`) onto the Netlify deploy area, or connect a GitHub repo as in Option A.
3. After deploy, go to **Domain settings** → **Add custom domain** → enter `tadiwanashe.com`.
4. Follow Netlify’s instructions to update DNS at your registrar so the domain points to Netlify.

---

## Quick deploy without Git (Vercel CLI)

1. Install Node.js from [nodejs.org](https://nodejs.org).
2. Install Vercel CLI: `npm i -g vercel`
3. In your project folder run: `vercel`
4. Log in and follow the prompts. Then add the domain in the Vercel dashboard as in Option A, step 3.

---

**Summary:** Deploy the folder to Vercel or Netlify, then in the host’s dashboard add the custom domain **tadiwanashe.com** and point your domain’s DNS to the host. The link will be **https://tadiwanashe.com** once DNS is set and SSL is active.
