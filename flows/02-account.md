# Account Management
- Email Verification
- Reset / Change Password
- Leave Account

# Email Verification
    Client (App)
    ↓
    Authentication API
    ↓
    Email Decryption & Validation
    ↓
    External Membership System
        - Email verification check
        - Verification email delivery
    ↓
    Verification Result Returned

# Reset Password

    Client
    ↓
    Password Reset API
    ↓
    Input Validation & Decryption
    ↓
    External Membership System
        - Email validation
        - Reset email delivery
    ↓
    Reset Password Requested

# Change Password
    Authenticated Client
    ↓
    Password Change API
    ↓
    Token Validation & Identity Resolution
    ↓
    Credential Decryption
    ↓
    External Membership System
        - Password validation
        - Password update
    ↓
    Password Changed Successfully

# Leave Account

    Client
    ↓
    Account Deletion API
    ↓
    Identity Verification & Decryption
    ↓
    External Membership System
        - Account removal
    ↓
    Device & Blackbox Cleanup
    ↓
    Local Data Deletion
    ↓
    External Device Certification Cleanup
    ↓
    Account Deletion Completed

