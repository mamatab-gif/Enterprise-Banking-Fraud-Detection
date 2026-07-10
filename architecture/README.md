1. User uploads CSV
        │
        ▼
Amazon S3
        │
        ▼
Storage Integration
        │
        ▼
External Stage
        │
        ▼
Snowpipe
        │
        ▼
RAW Tables
        │
        ▼
Stream captures only new rows
        │
        ▼
Task runs every minute
        │
        ▼
Stored Procedure executes
        │
        ▼
Fraud rules applied
        │
        ▼
Fraud records inserted into GOLD
        │
        ├─────────────► Audit table updated
        │
        ▼
Reporting View
        │
        ▼
Dynamic Table refreshes
        │
        ▼
Alert checks for fraud
        │
        ▼
Alert log updated

Details
