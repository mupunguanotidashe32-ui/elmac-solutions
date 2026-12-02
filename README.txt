ELMAC SOLUTIONS — PostgreSQL deployment package

This version uses Neon PostgreSQL for application data and login sessions. It no longer uses SQLite.

RENDER SETTINGS
- Runtime: Node
- Branch: main
- Root Directory: leave blank (if package.json is in repository root)
- Build Command: npm install
- Start Command: npm start

REQUIRED RENDER ENVIRONMENT VARIABLES
- DATABASE_URL: Neon connection string (keep private)
- SESSION_SECRET: a unique random string of at least 32 characters
- ADMIN_NAME: ELMAC Administrator (or your preferred admin name)
- ADMIN_EMAIL: your chosen administrator email
- ADMIN_PASSWORD: a strong unique administrator password
- NODE_ENV: production

The server creates the PostgreSQL tables and PostgreSQL-backed session table automatically at startup. Keep the Neon database and Render service in compatible regions where possible.

IMPORTANT
- Never commit .env or real passwords/connection strings to GitHub.
- Payment submissions are records awaiting manual verification; this package does not directly process bank, EcoCash or cash payments.
- Agreement acceptance is recorded; this is not a full electronic-signature/countersignature workflow.
- Change the example admin credentials before deploying.
