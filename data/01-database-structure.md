# Database Structure
    tbl_member ──┬──< tbl_device
                ├──< tbl_blackbox ──┬──< tbl_record
                │                   ├──< tbl_drivelog
                │                   ├──< tbl_geofence
                │                   ├──< tbl_emergency_noti
                │                   ├──< tbl_terms_agree_yn
                │                   ├──< tbl_stream_playlog
                │                   ├──< tbl_stream_logsum
                │                   └──< tbl_stream_limitation_blackbox
    tbl_terms ────┘
    tbl_stream_limitation ──< tbl_stream_limitation_blackbox
    tbl_stream_rule_convert ──< (joined by model with blackbox)


    tbl_member (User)
    └── tbl_blackbox (Device)
            ├── tbl_record ─┬─> tbl_stream_callhistory
            │                └─> tbl_stream_playlog
            ├── tbl_drivelog ─┬─> tbl_geofence
            │                  └─> tbl_period
            ├── tbl_emergency_noti
            ├── tbl_device
            ├── tbl_stream_limitation_blackbox ──> tbl_stream_role_model
            └── tbl_terms_agree_yn
