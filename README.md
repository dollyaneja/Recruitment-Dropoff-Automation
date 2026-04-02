# Recruitment Dropoff Automation

## 📖 Project Overview
Recruitment processes often face candidate drop-offs due to delays in communication and follow-ups.  
This project automates candidate engagement using **n8n**, **Google Sheets**, and **Gmail** to reduce drop-off risk and improve recruitment efficiency.

---

##  Problem Statement
Recruiters struggle to track candidate engagement manually:
- Candidates lose interest if not contacted promptly.
- High-risk candidates often go unnoticed.
- Manual follow-ups consume time and lead to errors.

This automation solves the problem by:
- Classifying candidates into **High**, **Medium**, and **Low** risk levels.
- Sending timely updates to candidates.
- Alerting HR teams to follow up with at-risk candidates.

---

## ⚙️ n8n Workflow
The workflow includes:
1. **Google Sheets Trigger** → Starts when a new candidate row is added.
2. **Risk Classification** → Based on days since last contact:
   - High Risk → > 4 days
   - Medium Risk → > 2 days
   - Low Risk → ≤ 2 days
3. **Data Processing** → Candidate details appended to a processed sheet.
4. **Automated Emails**:
   - Status update sent to candidates.
   - Risk alert sent to HR team.
   <img width="1920" height="1080" alt="Screenshot (32)" src="https://github.com/user-attachments/assets/4e7bbcaa-7eee-4948-9150-9cd1858872de" />



## 📊 Dashboard

- Total Candidates: 18  
- High Risk Candidates: 5  
- Avg Days Since Last Contact: 3.22  

- Risk Distribution: Low, Medium, High  
- Roles Applied: Data Analyst, HR Executive, Recruiter, Operations  
- Availability: Immediate, 15 Days, 30 Days  

- Charts:
  - Candidates by Drop-Off Risk  
  - Risk Distribution (Pie)  
  - Roles Applied (Bar)  
  - Avg Contact Delay by Risk Level  

- Candidate Table:  
  Columns → Candidate Name | Role Applied For | Days Since Last Contact | Risk Level  

---

![Recruitment Dashboard]<img width="1920" height="1080" alt="Screenshot (37)" src="https://github.com/user-attachments/assets/5735ac9f-9109-4b16-b298-d9591c3082c8" />


## 🔮 Future Scope

- Integration with ATS (Applicant Tracking Systems) for seamless recruitment.  
- Advanced analytics using Power BI / Tableau for deeper insights.  
- AI-based candidate scoring and engagement prediction.  
- Multi-channel communication (WhatsApp, SMS, LinkedIn).  
- Automated scheduling of interviews via calendar sync.  
- Scalability to handle large candidate datasets across departments.  

