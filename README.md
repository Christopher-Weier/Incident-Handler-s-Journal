# 📓 Incident Handler’s Journal  
**Focus:** Incident Detection · Incident Response · SOC Operations


---

## 📌 Overview
This repository documents a series of **incident handler journal entries** capturing real-world–style security events, investigations, and defensive activities. Each entry follows the **5 W’s methodology** (Who, What, When, Where, Why) to ensure consistent, thorough incident documentation.

The journal demonstrates the analytical process, tools used, and lessons learned across multiple incident types and security domains.

---

## 🏥 Incident Case Study: Healthcare Ransomware

**Description:** Ransomware attack targeting a U.S. healthcare organization  
**Tools Used:** SIEM  

### Summary
A known threat group conducted a phishing campaign against employees. Malicious email attachments delivered malware that infiltrated network devices and encrypted systems, resulting in loss of availability.

### Key Findings
- Initial access via spam/phishing emails  
- Malware executed after user interaction  
- Incident discovered during morning monitoring  

### Root Causes
- Insufficient employee security awareness  
- Weak spam filtering  
- Lack of early detection controls  

---

## 🖥️ Incident Case Study: Server Breach & Malware Installation

**Description:** Server compromise following a data breach  
**Tools Used:** NIST guidance  

### Summary
Organizational servers were breached, and malicious software was installed and executed.

### Key Findings
- Outdated firewall configurations  
- Weak password policy  

### Recommendations
- Update firewall rules to current standards  
- Enforce strong password policies  
- Implement Multi-Factor Authentication (MFA)

---

## 📧 Incident Case Study: Email Phishing Attempt

**Description:** Phishing email targeting HR department  
**Tools Used:** SIEM  

### Summary
A phishing email containing a malicious link was sent to HR. The department recognized the threat and escalated it without interacting with the payload.

### Key Findings
- Social engineering attempt using disguised links  
- Successful detection through user awareness  

### Preventative Measures
- Ongoing staff training  
- Reinforcement of phishing recognition techniques  

---

## 🔓 Incident Case Study: Unauthorized Access to PII

**Description:** Forced browsing attack against e-commerce application  
**Tools Used:** Suricata, SIEM  

### Summary
Threat actors exploited a web application vulnerability by manipulating URL parameters to access customer PII.

### Key Findings
- Input validation and authorization failures  
- Forced browsing attack technique  

### Recommendations
- Secure code review prior to deployment  
- Improved application access controls  

---

## 🐧 Security Activity: Linux File Permissions

**Description:** Permission auditing and hardening  
**Tools Used:** Linux  

### Summary
Linux file and directory permissions were reviewed and adjusted to ensure proper access control and reduced exposure to internal risk.

---

## 🗄️ Security Activity: SQL Log Analysis

**Description:** Monitoring and investigating suspicious activity  
**Tools Used:** SQL  

### Summary
SQL queries were used to investigate authentication activity, monitor permissions, and support proactive security monitoring.

---

## 🧠 Reflections and Lessons Learned

### Challenges
- IDS tooling required repeated troubleshooting due to stability issues  

### Growth
- Improved understanding of incident detection and response workflows  
- Increased appreciation for SIEM, SQL, and Linux as investigative tools  

### Preferred Tools
- SQL and Linux for their precision and efficiency  
- SIEM platforms for centralized visibility  
- Chronicle for advanced security analytics capabilities.

---

## 🎯 Key Skills Demonstrated
- Incident documentation using the 5 W’s  
- SOC-style incident analysis  
- Phishing and malware investigation  
- Web application security awareness  
- Linux and SQL security operations  
- Reflective analysis and continuous improvement  

---

## 📚 Conclusion
This incident handler’s journal highlights the importance of **structured documentation, consistent analysis, and reflective learning** in security operations. Maintaining detailed incident records strengthens detection capabilities, improves response quality, and supports long-term security maturity.
