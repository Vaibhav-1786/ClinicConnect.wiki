## Backend does not start

Check Python version, activate the virtual environment and run `pip install -r backend/requirements.txt`. Verify the MySQL settings in `.env`.

## Frontend cannot reach the API

Run the Flask API on port 5000 and the Vite frontend on port 5173 as documented. Verify that the frontend proxy configuration and `CORS_ORIGIN` match the local URLs.

## Database errors

Run `schema.sql`, then apply migrations `001` through `018` in order. The project describes these migrations as idempotent.

## Google Sign-In is unavailable

Set the backend `GOOGLE_CLIENT_ID` and frontend `VITE_GOOGLE_CLIENT_ID` with the appropriate OAuth client ID.

## Email OTP/recovery does not send

Configure the SMTP variables. In development, the project documents that reset links and OTPs can be returned in API responses when SMTP is not configured and production mode is not enabled.

## PWA features are not visible in development

Build and preview the frontend with `npm run build` and `npm run preview`.
