Email & Calendar Agent

An automated n8n workflow that reads incoming Gmail messages, classifies intent with a Groq-hosted LLM (qwen/qwen3.8-27b), checks Google Calendar availability with working-hour and time-zone rules, books meetings or proposes alternatives, schedules tiered reminders, and logs activity to Google Sheets.

Overview

The workflow combines email triage, calendar scheduling, reminder automation, and logging across 25 nodes:
1. Email Ingestion & Normalization — Gmail Trigger polls every minute and passes incoming messages to Normalize Email Data to extract sender, subject, body, threadId, and receivedAt.
2. AI Classification & Extraction — Email Classifier & Extractor Agent (qwen/qwen3.8-27b, temperature: 0.1) classifies each email into one of six categories (Meeting Request, Important / Urgent, Action Required, Information Only, Follow-Up, or Low Priority), extracts action items, deadlines, and requires_human_flag, drafts a reply, and extracts structured meeting_details.
3. Output Parsing & Routing — Parse & Normalize AI Output parses the JSON response (stripping markdown code fences if present), applies defaults (30 minutes, 10:00, UTC), and builds a 7-day lookup window. Is Meeting Request? routes non-meeting emails to Create Draft Reply and Log to Google Sheets.
4. Availability Check & Time-Zone Logic — Check Calendar Availability reads events from the primary Google Calendar. Handle Time Zone + Working Hours enforces Monday–Friday 09:00–18:00 working hours in the target IANA time zone with a 15-minute buffer before and after existing events, searching up to 5 days ahead in 30-minute steps if the requested slot is busy.
5. Booking or Alternative Proposal — Is Slot Available? routes open slots to Book Meeting and Send Confirmation, or busy slots to Propose Alternative Time and Log to Google Sheets.
6. Smart Reminder Cadence & Escalation — After booking, Compute Reminder Schedule sets timestamps for Wait 24h Before → Send 24h Reminder, Wait 1h Before → Send 1h Reminder, and Wait 10m Before → Send 10m Reminder. Finally, Check Attendee Response and No Response? trigger Escalate If No Response if no reply arrived after booking.

Tech Stack

• Orchestration: n8n (executionOrder: v1)
• LLM: Groq Chat Model (qwen/qwen3.8-27b, temperature: 0.1) with Structured Output Parser schema definition
• Email: Gmail OAuth2 (gmailTrigger v1.2, gmail v2.1)
• Calendar: Google Calendar OAuth2 (googleCalendar v1.3)
• Logging: Google Sheets OAuth2 (googleSheets v4.5, appending to Sheet1)

Setup & Usage

1. Import the Workflow
	• Open n8n and create a new workflow.
	• Import the exported Email & Calendar Agent JSON file.
2. Configure Credentials
	• Connect your Gmail OAuth2 credential to Gmail Trigger, Create Draft Reply, Send Confirmation, Propose Alternative Time, Send 24h Reminder, Send 1h Reminder, Send 10m Reminder, Check Attendee Response, and Escalate If No Response.
	• Connect your Groq API credential to Groq Chat Model.
	• Connect your Google Calendar OAuth2 credential to Check Calendar Availability and Book Meeting.
	• Connect your Google Sheets OAuth2 credential to Log to Google Sheets and set your target spreadsheet ID and sheet name (Sheet1).
3. Test & Activate
	• Run the workflow manually using the pinned sample email (Test: 30-minute Q1 roadmap meeting) to verify classification, calendar lookup, and logging.
	• Publish/activate the workflow so Gmail Trigger polls incoming messages automatically every minute.
