# Event Structure
## Web Chat Structure
Different events: "conversation-start", "conversation-closed"
```json
{
    "event": "conversation-closed",
    "chat": {
        "transcript": "...",
        "meeting_event": {
            "id": 123,
            "name": "...", 
            "agent_name": "...",
            "date": "1972-01-01",
            "duration_minutes": 120,
            "lead_time_minutes": 10
        },
        "user_emails": {
            "last_routed": "example1@example.com",
            "last_routed_user_id": 1,
            "closed_conversation": "example2@example.com", 
            "closed_conversation_user_id": 2,
            "meeting_scheduled": "example3@example.com",
            "meeting_scheduled_user_id": 3
        },
        "extracted_variables": {
            "name": "Susan",
            "email": "susan@example.com",
            "phone": "+1234567890",
            "company": "Example Inc.",
            "title": "VP of Sales"
        }
        "started_at": "1972-01-01T00:00:00Z"
    },
    "company": {
        "name": "",
        "domain": "",
        "hq_location": "",
        "annual_revenue": 0,
        "employee_count": 0,
        "icp": false
    }
}
```
## Voice Structure
Different events: "call-start", "call-end", "call-analyzed", "call_inbound"
```json
{
    "event": "call-ended",
    "call": {
        "call_type": "phone",
        "call_direction": "outbound",
        "from_number": "+1234567890",
        "to_number": "+1234567890",
        "call_duration": 120,
        "call_start_time": "1972-01-01T00:00:00Z",
        "call_end_time": "1972-01-01T00:00:00Z",
        "call_status": "completed",
        "metadata": {},
        "extracted_variables": {
            "name": "Susan",
            "email": "susan@example.com",
            "phone": "+1234567890",
            "company": "Example Inc.",
            "title": "VP of Sales"
        },
        "disconnect_reason": "user_hangup",
        "transcript": "...",
        "transcript_object": [ [Object], ...],
        "transcript_with_tool_calls": [ [Object], [Object], ... ],
        "meeting_event": {
            "id": 123,
            "name": "...",
            "agent_name": "...",
            "date": "1972-01-01",
            "duration_minutes": 120,
            "lead_time_minutes": 10
        },
        "opt_out_sensitive_data": false
    },
    "company": {
        "name": "",
        "domain": "",
        "hq_location": "",
        "annual_revenue": 0,
        "employee_count": 0,
        "icp": false
    }
}
```
If metadata or custom variables are empty they will be omitted from the webhook event payload


### Custom Functions/Triggers
**Name of Trigger**: "email-send"

**Description**: "..." -> Informs action

**Webhook URL**: "{webhook_url}"

**Timeout**: 120000

**Parameters (Optional)**:
```json
{
    "type": "object",
    "properties": {
        "name": {
            "type": "string",
            "description": "First answer after finishing intro set of questions. Should be the name of the user."
        },
        "email": {
            "type": "string",
            "description": "Second answer after finishing intro set of questions. Email address of the current user."
        }
    },
    "required": [
        "email"
    ]
}
```

Speak during execution (after 2 seconds say something): True/False

Speak after execution: True/False