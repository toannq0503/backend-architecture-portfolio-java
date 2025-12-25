# Authentication Flows
- Sign Up
- Sign In
- Sign Out

# Sign Up
    Client (App / Web)
    ↓
    Authentication API
    ↓
    Account Service
    ↓
    External Membership System
        - Email verification
        - Account creation
    ↓
    Local Account Persistence
    ↓
    Sign-up Completed
# Sign In
    Client (App / Web)
    ↓
    Authentication API
    ↓
    Credential Decryption & Validation
    ↓
    External Authentication System
    ↓
    Account Synchronization
    ↓
    Device / Blackbox Synchronization
    ↓
    Token Generation
    ↓
    Authenticated Response

# Sign out
    Client (App)
    ↓
    Authentication API
    ↓
    Session & Device Cleanup
    ↓
    Local State Update
    ↓
    Sign-out Completed



