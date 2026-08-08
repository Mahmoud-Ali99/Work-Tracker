📖 Context

A telecommunications call center support environment where operations teams regularly require reports, data extractions, automations, credentials support, bonus calculations, report changes, and various business requests. Managing these requests manually made it difficult to track ownership, progress, and team performance.

🎯 Need (Problem)

The business needed a centralized solution to:

Track all requests submitted to the reporting team.
Monitor request ownership and status.
Automate communication with stakeholders.
Measure team performance using objective KPIs.
Track SLA compliance and missed deadlines.

🛠 Solution

I designed and developed a Work Tracker Management System using SharePoint, Power Automate, and Power BI.

Operations teams submit requests through a SharePoint form across multiple categories, including:

📋 New Creation
🏗️ Data Extraction
💲 KPI / VPP
📊 Stack Rank
💸 Bonus
⚙️ Report Change
🏓 Report Dispute
🚀 Automation
🪑 Seating Plan
🪪 Credentials
✉️ Feedback
🧨 Query / Concern

Power Automate manages the full request lifecycle by:

Sending notifications when new requests are submitted.
Notifying users when a request is assigned and in progress.
Sending reminder emails one hour before deadlines.
Sending completion emails with resolution details.
Recording every status change in a separate SharePoint Events repository.

The Events repository creates a complete audit trail used to calculate performance metrics such as response rate, completion rate, SLA compliance, and missed deadlines.

💻 Tech Stack
📊 Power BI
⚡ Power Automate
📋 SharePoint Online
🧹 Power Query
➗ DAX
🔗 Data Modeling
📈 Business Impact


Centralized request management process.
Eliminated manual follow-ups through automated notifications.
Improved accountability through ownership tracking.
Enabled KPI-based performance measurement.
Automated SLA and deadline monitoring.
Provided managers with real-time visibility into team workload and productivity.
