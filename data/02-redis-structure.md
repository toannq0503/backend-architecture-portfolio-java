# Redis Structure
    Blackbox devices send data (status, location, stream info) to the App Server. (*)

    App Server processes and writes critical real-time data to Redis (state, URL, mapping).

    When Client App or Admin Dashboard requests live or recent data (e.g. stream info, current location):
    → App Server reads directly from Redis instead of the database.

    Redis automatically expires keys after the configured TTL (60s to several minutes), ensuring freshness.

    Long-term data (videos, logs, records, etc.) are still persisted in the DBMS.
