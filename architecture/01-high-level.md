# High-Level Architecture

## Components
- Mobile App / Web App
- Backend API Server
- Redis (Cache / Session / PubSub)
- MySQL (Primary DBMS)
- Blackbox Server
- Amazon S3 (Video Storage)
- Batch / Cleanup Server

# Analysis of Server Interactions (Interactions)
    1. App ↔ DB/Redis
    App Server reads/writes user data, record, SOS.

    Redis stores session/token to reduce frequent DB queries.

    2. Blackbox ↔ DB/Redis/S3
    Receives data from devices → writes metadata to DB.

    Upload file → save link S3.

    Redis saves streaming status and  publish event (e.g., start/stop live stream) to notify the App Server.).

    3. Admin ↔ DB/Redis
    Reads aggregated and real-time data from MySQL and Redis.

    Displays dashboards, logs, and statistics for admin monitoring.

    Does not write to Redis (read-only usage).

    4. Batch ↔ DB/Redis/S3
    Periodically deletes old logs and records.

    Cleans up files in Amazon S3 no longer linked in DB.

    Resets expired keys in Redis.

    Writes batch execution logs and status updates back to DB.
