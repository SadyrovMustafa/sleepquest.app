# SleepQuest Website

Static landing page for SleepQuest app. Deploy to Vercel.

## Deploy to Vercel

1. Create a new repo or use a subfolder:
   - Option A: Push `website/` to a separate GitHub repo
   - Option B: Use Vercel's "Include source files outside of the Root Directory" — set Root Directory to `website`

2. Connect to Vercel: [vercel.com/new](https://vercel.com/new)

3. Add custom domain `sleepquest.app` in Vercel project settings

## URLs

| Page    | URL                    |
|---------|------------------------|
| Home    | https://sleepquest.app |
| Support | https://sleepquest.app/support |
| Privacy | https://sleepquest.app/privacy |
| Terms   | https://sleepquest.app/terms |

## Local preview

```bash
cd website
npx serve .
# or: python3 -m http.server 8080
```
