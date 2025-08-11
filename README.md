# FabSol Site (Next.js + NextAuth + Tailwind)

## Quick Start
```bash
npm i
npm run dev
```
Open http://localhost:3000

## Environment Variables (.env.local)
```
NEXTAUTH_SECRET=replace-with-random-32-64chars
NAVER_CLIENT_ID=your-naver-client-id
NAVER_CLIENT_SECRET=your-naver-client-secret
# If running locally and needed:
# NEXTAUTH_URL=http://localhost:3000
```

## Naver Developers Console
- Callback URLs:
  - http://localhost:3000/api/auth/callback/naver
  - https://YOURDOMAIN/api/auth/callback/naver

## Deploy (Vercel)
- Import repo or Upload ZIP
- Add env vars above
- No `vercel.json` required
- Node 18.x is auto

## Smart Store Links
- https://smartstore.naver.com/fabsol/products/11785367210
- https://smartstore.naver.com/fabsol/products/12013426571
