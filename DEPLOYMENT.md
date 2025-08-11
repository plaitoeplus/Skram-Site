# Deploying SKRAM Website to Vercel

This project is configured for easy deployment to Vercel as a static website (frontend only).

## Prerequisites

1. Push your code to a GitHub repository
2. Have a Vercel account (free tier works fine)

## Deployment Steps

### Option 1: Automatic Deployment (Recommended)

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click "New Project"
3. Import your GitHub repository
4. Vercel will automatically detect the `vercel.json` configuration
5. Click "Deploy"

The `vercel.json` file is already configured with:
- Build command: `npm install && cd client && npm install && npm run build`
- Output directory: `client/dist`
- SPA routing rewrites for React Router

### Option 2: Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy from project root
vercel

# Follow the prompts:
# - Link to existing project? N
# - Project name: skram-website (or your choice)
# - Directory: ./
# - Want to override settings? N
```

### Option 3: Manual Build and Deploy

```bash
# Build the frontend
cd client
npm install
npm run build

# Deploy the dist folder
vercel --prod client/dist
```

## Environment Variables

Since this is a static deployment, no server-side environment variables are needed.

## Custom Domain

After deployment:
1. Go to your project dashboard on Vercel
2. Click "Settings" → "Domains"
3. Add your custom domain
4. Follow DNS configuration instructions

## Troubleshooting

- **Build fails**: Check that all dependencies are properly listed in both root and client package.json
- **404 on refresh**: The `vercel.json` rewrites should handle SPA routing
- **Missing assets**: Ensure all imports use relative paths from the client directory

## Notes

- This deployment includes only the frontend (static website)
- Contact forms and server features are removed for static deployment
- The website will be fully functional as an informational site
- For full-stack features, consider using Vercel Functions or Replit Deployments instead