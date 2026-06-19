mcsts
- id
- name
- address
- created_at
- updated_at

users
- id
- mcst_id
- name
- email
- phone
- password_hash
- role
- status
- created_at
- updated_at

vendors
- id
- mcst_id
- company_name
- contact_name
- email
- phone
- status
- created_at
- updated_at

complaints
- id
- mcst_id
- submitted_by_user_id
- assigned_ma_user_id
- assigned_vendor_id nullable
- title
- description
- category
- location
- priority
- status
- submitted_at
- assigned_at nullable
- work_started_at nullable
- work_completed_at nullable
- verified_at nullable
- closed_at nullable
- created_at
- updated_at

complaint_updates
- id
- complaint_id
- user_id
- message
- visibility
- created_at

complaint_attachments
- id
- complaint_id
- uploaded_by_user_id
- file_url
- file_name
- file_type
- created_at

complaint_status_history
- id
- complaint_id
- from_status
- to_status
- changed_by_user_id
- created_at

notifications
- id
- user_id
- complaint_id nullable
- type
- title
- message
- read_at nullable
- created_at

audit_logs
- id
- mcst_id
- actor_user_id
- entity_type
- entity_id
- action
- metadata_json
- created_at

Status enum
{
OPEN
ASSIGNED
IN_PROGRESS
PENDING_VERIFICATION
CLOSED
}

Optional future enum
{
REJECTED
REOPENED
CANCELLED
}