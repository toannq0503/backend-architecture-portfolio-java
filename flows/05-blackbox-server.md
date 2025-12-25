# Blackbox Server
- Video Upload
- Long Polling
- Emergency Notification

# Upload Record (Video Upload) Flow
    Blackbox Device
    ↓
    Upload Initialization API
    ↓
    Request Validation & Upload Authorization
    ↓
    Upload Target Information Returned
    ↓
    Video Upload to Object Storage
    ↓
    Upload Completion Notification
    ↓
    Record Metadata Persistence
    ↓
    Notification Triggered

# Drivelog Long Polling Flow
    Blackbox Device
    ↓
    Long Polling Request
    ↓
    Server Waits for Event
    ←───────────────┐
                    │
    Mobile App Event Trigger
    ↓               │
    Event Notification API
    ↓               │
    Server Publishes Event
    └───────────────→
    Long Polling Response Returned
    ↓
    Blackbox Starts / Stops Action

# Emergency Notification (SOS) Flow
    Blackbox Device
    ↓
    Emergency Notification API
    ↓
    Request Validation
    ↓
    Emergency Data Persistence
    ↓
    Location Resolution (if needed)
    ↓
    Push Notification Dispatch
    ↓
    Emergency Handling Completed