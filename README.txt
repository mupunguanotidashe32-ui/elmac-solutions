ELMAC SOLUTIONS – SECURE WEBSITE PACKAGE
========================================

WHAT IS INCLUDED
- Responsive ELMAC public website and supplied ELMAC logo.
- Ordered visitor journey: Home → Explore services → Join ELMAC → Secure role workspace → Contact.
- Separate customer, supplier, transport operator and administrator workspaces.
- SQLite database created automatically on first server start.
- Password hashing (bcrypt), server-side sessions, HTTP security headers, login/register rate limiting,
  HttpOnly/SameSite cookies, server-side role checks and admin-only record management.
- Database tables: users, enquiries, listings, agreements and payments.

REQUIREMENTS
- Node.js 20 or newer and npm.
- A server/hosting environment that can run a Node.js application and persist local files.

SETUP
1. Extract this ZIP on your computer or server.
2. Open a terminal in the extracted folder.
3. Run: npm install
4. Copy .env.example to .env.
5. Set a unique SESSION_SECRET (at least 32 characters) and strong ADMIN_EMAIL / ADMIN_PASSWORD. The server will refuse to start without a valid SESSION_SECRET.
   Do not share the admin credentials. Do not deploy with the example values.
6. Run: npm start
7. Visit http://localhost:3000
8. Sign in with the admin email and password you placed in .env.

DATABASE
SQLite file elmac.sqlite and session store sessions.sqlite are created at runtime in the app
working directory. Back them up securely and persist this directory when deploying. Do not
place the database in a public web folder.

ACCESS CONTROL
- Public visitors: public pages and registration/login only.
- Customers: own enquiries, own agreements and own payment records.
- Suppliers: own product/service listings, own agreements and payment records.
- Transport operators: own account workspace and agreement/payment records.
- Admin: all user, enquiry, listing, agreement and payment records, with status-management tools.
The server enforces roles; hiding a tab in the browser is not the security boundary.

IMPORTANT PRODUCTION NOTES
- Use HTTPS behind a correctly configured reverse proxy when deploying.
- Set NODE_ENV=production and a strong SESSION_SECRET.
- Configure backups, database file permissions, monitoring, email delivery and a privacy policy.
- The site records payment claims; it does NOT connect to a bank, EcoCash or card processor,
  and does not independently verify that money was received.
- The agreement workflow stores acceptance and a submission record. The downloadable MOU
  template supplied in the original package is retained separately; electronic signature,
  legal review and admin countersignature workflow should be added before treating this as
  a legally executed contract.
- Public enquiries use the visitor's email application. Authenticated customer enquiries are
  saved in the database.
- This is a deployable starter implementation, not a substitute for a security audit.
