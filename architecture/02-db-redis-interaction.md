# DBMS & Redis Interaction

Mobile App
    ↕ (REST API)
    App Server ────┬──► MySQL (DBMS)
                    │
                    ├──► Redis (Cache / PubSub / Session)
                    │
                    └──► Blackbox Server ───► Amazon S3 (Video Storage)
                                        │
                                        └──► Batch Server
                                                │
                                                └──► DB + Redis + S3 cleanup
    Admin Server ↔ DB + Redis (read-only for monitoring)
