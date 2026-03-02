# INTERDICTOR - Intelligent Operational Command Platform

## Deployment
- The project is designed to be deployed as a full-stack Node.js/Express application.
- For deployment on platforms like Vercel, the backend would need to be adapted to Serverless Functions or hosted on a platform that supports persistent Node.js servers (e.g., Railway, Render, or Replit's own deployment).
- **GitHub Integration**: The user preferred not to use the Replit GitHub connector. Manual export to GitHub is required.
- **Database**: Uses Replit's managed PostgreSQL. For external deployment, `DATABASE_URL` must be pointed to a compatible PostgreSQL instance.

## Technical Stack
- **Frontend**: React, Tailwind CSS, Shadcn UI, Lucide Icons.
- **Backend**: Node.js, Express.
- **Database**: PostgreSQL with Drizzle ORM.
- **AI**: OpenAI (via Replit AI Integrations).

## AWS Integration
- Currently simulates AWS events (CloudWatch, S3) in the seed data.
- To integrate real AWS events, set up an AWS SDK client using secrets for `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.
