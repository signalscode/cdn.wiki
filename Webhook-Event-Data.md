# Event Structure
## Web Chat Structure
Different events: "conversation-start", "conversations-closed"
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
    },
    "contact": {
        "tenant_id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "middle_name": "Robert",
        "preferred_name": "Johnny",
        "name": "John Smith",
        "honorific": "Mr.",
        "phone": "+1 (555) 123-4567",
        "home_phone": "+1 (555) 987-6543",
        "mobile_phone": "+1 (555) 234-5678",
        "other_phone": "+1 (555) 876-5432",
        "email": "john.smith@example.com",
        "other_email": "johnny.smith@gmail.com",
        "birthdate": "1985-06-15T00:00:00Z",
        "description": "Senior Software Engineer with 10+ years of experience",
        "title": "Senior Software Engineer",
        "lead_source": "Website Form",
        "lead_score": 85,
        "created_by_user_id": 123,
        "company_name": "TechCorp Inc.",
        "company_website": "https://techcorp.example.com",
        "company_industry": "Technology",
        "company_employee_count": "500-1000",
        "company_revenue": "$10M-$50M",
        "enriched_fields": ["company_name", "title", "linkedin_handle"],
        "enriched_timestamp": "2024-03-20T15:30:00Z",
        "city": "San Francisco",
        "state": "CA",
        "country": "United States",
        "bio": "Experienced software engineer specializing in cloud architecture and microservices",
        "role": "Senior Software Engineer",
        "seniority": "Senior",
        "linkedin_handle": "johnsmith",
        "company_sector": "Enterprise Software",
        "company_phone": "+1 (555) 555-5555",
        "company_description": "Leading provider of cloud-based enterprise solutions",
        "company_location": "San Francisco, CA",
        "company_timezone": "America/Los_Angeles",
        "company_twitter_handle": "techcorp",
        "company_tech": ["Python", "AWS", "Docker", "Kubernetes", "React"],
        "company_linkedin_handle": "techcorp-inc",
        "avatar_url": "https://example.com/avatars/john-smith.jpg",
        "company_avatar_url": "https://example.com/company-logos/techcorp.png",
        "facebook_handle": "john.smith.123",
        "twitter_handle": "johnsmith",
        "instagram_handle": "johnsmith",
        "domain": "example.com",
        "source": "form",
        "source_id": 456,
        "traffic_source": "Google",
        "persona_id": 789,
        "custom_fields": {
            "department": "Engineering",
            "project_interest": "Cloud Migration",
            "budget_range": "$50,000-$100,000",
            "timeline": "Q2 2024"
        }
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
Contact will be omitted from the data if the conversation was not with a new/current contact in Signals.
## Voice Structure
Different events: "call_started", "call_ended", "call_analyzed"
```json
{
    "event": "call_ended",
    "call": {
        "call_type": "phone_call",
        "call_direction": "outbound",
        "from_number": "+1234567890",
        "to_number": "+1234567890",
        "call_duration": 120,
        "call_start_time": "1972-01-01T00:00:00Z",
        "call_end_time": "1972-01-01T00:00:00Z",
        "call_status": "ended",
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
        "opt_out_sensitive_data": false,
        "call_analysis": {
            "call_summary": "...",
            "in_voicemail": false,
            "user_sentiment": "...",
            "call_successful": true,
            "custom_analysis_data": {
                "failed_qualified_question": ""
            }
        }
    },
    "company": {
        "name": "Example Name",
        "domain": "example.com",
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

**Description**: "Check for user gathered data after asking for both name and email address" -> Informs action

**Webhook URL**: "{webhook_url}"

**Timeout**: 120000

**Parameters (Optional)**:
```json
{
    "type": "object",
    "properties": {
        "name": {
            "type": "string",
            "description": "The name of the current user."
        },
        "email": {
            "type": "string",
            "description": "Email address of the current user."
        }
    },
    "required": [
        "email"
    ]
}
```

**Speak during execution (after waiting for 2 seconds say something)**: True/False

**Speak after execution**: True/False