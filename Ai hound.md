# ClaimHound AI — Full-Stack Web, iOS, Google Play & MongoDB Atlas Starter Kit

## 1. Connect Your MongoDB Atlas Cloud Cluster
1. Copy `.env.example` to `.env` and paste your `MONGODB_URI` from MongoDB Atlas.
2. Install packages and initialize your Atlas collections:
   ```bash
   npm install
   npm run init:db
   ```
3. In MongoDB Atlas UI -> **Atlas Search**, create a Vector Search index named `grant_vector_index` on `claimhound.grant_programs` using `mongodb/atlas_vector_index.json`.

## 2. Run the Live Front-End + Back-End Server
```bash
npm start
# Open http://localhost:3000
```

## 3. Run the Lean 4-Part Autonomous Marketing Loop
Schedule daily at 7:00 AM via cron, GitHub Actions, or n8n:
```bash
npm run marketing:run
# Syncs SEO grant pages from Atlas, enforces knowledge/compliance.md, writes morning-brief.md, and pings Slack only on escalations
```

## 4. Ship to Apple App Store (iOS) & Google Play (Android)
```bash
npx cap add ios
npx cap add android
npx cap sync
npx cap open ios      # Archive & upload to Apple App Store Connect
npx cap open android  # Generate signed AAB for Google Play Console
```
