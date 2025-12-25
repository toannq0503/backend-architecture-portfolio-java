# Streaming & Live View
- Start / Stop Stream
- Live View State via Redis


# Stream Blackbox (Live View) Flow
    Client (Mobile App)
    ↓
    Live View API
    ↓
    Streaming Limitation Validation
    ↓
    Device & Stream Metadata Resolution
    ↓
    Storage Preparation
    ↓
    Real-time Streaming State Registration
    ↓
    Blackbox Event Dispatch
    ↓
    Live View Information Returned


# Driving Log Initialization Flow
    Blackbox Device
    ↓
    Driving Log Initialization API
    ↓
    Device & Policy Validation
    ↓
    Configuration Resolution
    ↓
    Initialization Parameters Returned


# Driving Log Data Ingestion Flow
    Blackbox Device
    ↓
    Driving Data API
    ↓
    Driving Data Persistence
    ↓
    Geofence Tracking Update
    ↓
    Acknowledgment Returned

# Driving Log File Upload Flow
    Blackbox Device
    ↓
    Log File Upload API
    ↓
    File Decompression & Validation
    ↓
    Driving Log File Persistence
    ↓
    Acknowledgment Returned

# Driving Trace Synchronization Flow
Blackbox Device
  ↓
Driving Trace Query API
  ↓
Geofence Synchronization
  ↓
Trace Information Returned