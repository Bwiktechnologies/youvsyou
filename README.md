<div align="center">
<!-- <img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" /> -->
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/5307b01b-a58b-4716-87bb-c0baac030607

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Database API Configuration

If you need to change the API endpoint for the database, you can do so by editing the following file:

👉 **[`src/config.ts`](src/config.ts)**

All frontend API calls are centrally configured there. Simply open the file and update the URL to point to your new database API.

## Run with Docker (Recommended)

To run the entire full-stack application (Frontend, Backend, and MySQL database) in a completely isolated containerized environment, simply run:

```bash
docker-compose up --build
```

This will automatically:
1. Start a MySQL database and create the `you_vs_you` table.
2. Start the Express backend on `http://localhost:5000`.
3. Start the Vite React frontend on `http://localhost:5173`.

*Note: Changes you make to the code locally will automatically sync and hot-reload inside the containers.*
