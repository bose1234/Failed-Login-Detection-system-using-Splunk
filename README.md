# Failed-Login-Detection-system-using-Splunk
Brute-force login attempts are one of the most common attack vectors used by malicious actors to gain unauthorized access. This project demonstrates how to use Splunk to detect and analyze failed SSH login attempts from authentication logs.
The project highlights a real-world SIEM (Security Information and Event Management) use-case:

Detecting failed login attempts

Identifying brute-force patterns

Visualizing login activity

Creating actionable alerts

🔹 Project Architecture
[ Authentication Logs ] → [ Splunk Indexer ] → [ SPL Queries ] → [ Dashboard / Alerts ]


Dataset: Authentication log entries (both failed and successful attempts) in Excel format

Platform: Splunk Enterprise (local instance)

Source System: Ubuntu Server (simulated authentication logs)

🔹 Dataset Description

The dataset (failed_login_data.xlsx) includes:

Timestamp	Host	User	Source_IP	Status
2025-08-20 14:21:05	ubuntu	admin	192.168.1.50	Failed
2025-08-20 14:25:12	ubuntu	bose	192.168.1.10	Successful
2025-08-20 14:22:11	ubuntu	root	203.0.113.15	Failed
2025-08-20 14:23:45	ubuntu	test	198.51.100.22	Failed

Fields collected:

Timestamp – When the login attempt occurred

Host – Target system

User – Username used

Source_IP – Originating IP address

Status – Login result (Failed or Successful)

🔹 Splunk Queries (SPL)
🔍 1. View all login attempts
index=failed_logins
| table Timestamp Host User Source_IP Status

🔍 2. Show only failed logins
index=failed_logins Status="Failed"
| table Timestamp User Source_IP

🔍 3. Failed logins by Source IP
index=failed_logins Status="Failed"
| stats count as Failed_Attempts by Source_IP
| sort - Failed_Attempts

🔍 4. Failed logins by User
index=failed_logins Status="Failed"
| stats count as Failed_Attempts by User
| sort - Failed_Attempts

🔍 5. Failed vs Successful logins
index=failed_logins
| stats count by Status

🔍 6. Detect brute-force attempts (>3 failures)
index=failed_logins Status="Failed"
| stats count by Source_IP
| where count > 3

🔹 Dashboard Design

Panels included:

Bar Chart → Top source IPs with failed login attempts

Table → Failed logins by username

Pie Chart → Failed vs Successful login ratio

Line Chart → Failed logins over time

Single Value Panel → Brute-force IPs (IPs with >3 attempts)

🔹 Findings

Multiple failed login attempts originated from 192.168.1.50 and 203.0.113.15, suggesting brute-force activity.

The root account was a frequent target — consistent with real-world attacker behavior.

Legitimate user logins (e.g., bose) were successful and came from a trusted IP (192.168.1.10).

🔹 Conclusion

This project demonstrates how Splunk can be used to:

Detect unauthorized login attempts

Monitor brute-force attack patterns

Provide visibility into authentication activity

Generate security alerts for proactive response

🔹 Next Steps / Future Enhancements

Extend log collection to Windows Sysmon for advanced endpoint monitoring

Integrate with GeoIP lookups to identify the geographical origin of attacks

Automate incident response using Splunk alerts (e.g., block IPs after threshold)

📂 Repository Structure
/Failed-Login-Detection
│── dataset/failed_login_data.xlsx     # Sample authentication logs
│── dashboard_screenshots/             # Exported Splunk dashboard screenshots
│── README.md                          # Project documentation
