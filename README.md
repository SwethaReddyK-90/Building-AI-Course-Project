# Building-AI-Course-Project
AI-CAPA-Assistant is an AI-powered tool that helps organizations manage Corrective and Preventive Actions (CAPA). It analyzes nonconformities, audit findings, complaints, and quality issues to identify root causes, assess risks, and recommend actions, improving compliance, efficiency, and quality outcomes.
# AI-CAPA-Assistant
Building AI Course project

# Project Title
AI-CAPA-Assistant

## Summary

AI-CAPA-Assistant is an AI-powered quality and compliance platform that streamlines CAPA processes through intelligent root cause analysis, risk assessment, corrective & preventive action recommendations & its effectiveness check supporting ISO 9001, 13485, 14001, FDA, and EU MDR compliance.

## Background

Which problems does your idea solve? How common or frequent is this problem? What is your personal motivation? Why is this topic important or interesting?

**Problem 1: Time-consuming CAPA investigations**
Quality teams spend significant time collecting data, analyzing issues, and documenting investigations, which delays problem resolution.

**Problem 2: Inconsistent root cause analysis**
The quality of investigations often depends on individual experience, leading to inconsistent conclusions and recurring issues.

**Problem 3: Regulatory compliance challenges**
Organizations must comply with standards and regulations such as ISO 13485, FDA, and EU MDR, which require extensive documentation and traceability.

**Problem 4: Repeated quality issues**
Ineffective corrective and preventive actions can result in recurring nonconformities, customer complaints, and audit findings.

**Problem 5: High operational costs**
Manual CAPA management consumes significant resources and increases the cost of maintaining compliance and quality systems.

**How common is the problem?**
These challenges are common across medical device, pharmaceutical, biotechnology, and manufacturing companies worldwide.

**My personal motivation**
Through my experience in quality assurance and regulated industries, I have seen how much effort teams spend on investigations, documentation, and compliance activities. I want to use AI to make these processes faster, more consistent, and more effective.

**Why is this important?**
Effective CAPA management improves product quality, regulatory compliance, patient safety, customer satisfaction, and overall business performance.

## How is it used?

Describe the process of using the solution. In what kind situations is the solution needed (environment, time, etc.)? Who are the users, what kinds of needs should be taken into account?

<img width="1536" height="1024" alt="AI-CAPA-Assistant-repository image" src="https://github.com/user-attachments/assets/2ef4e3e8-9e92-4896-a1f8-6ed94c02e0d5" />


def analyze_issue(issue_description):
issue = issue_description.lower()

    # Internal Audit
    if "internal audit" in issue:
        root_cause = "Process non-compliance identified during internal audit"
        action = "Perform root cause analysis, update procedures, retrain personnel, and verify effectiveness"

    # External Audit
    elif "external audit" in issue:
        root_cause = "Regulatory or standard requirement not adequately implemented"
        action = "Address audit observation, update QMS documentation, implement CAPA, and monitor effectiveness"

    # Major Nonconformity
    elif "major nonconformity" in issue:
        root_cause = "Systemic process failure"
        action = "Conduct comprehensive root cause analysis, implement corrective actions, and perform management review"

    # Minor Nonconformity
    elif "minor nonconformity" in issue:
        root_cause = "Localized process deviation"
        action = "Correct the issue, update documentation if needed, and monitor recurrence"

    # Supplier Issues
    elif "supplier" in issue:
        root_cause = "Supplier quality issue"
        action = "Review supplier controls, conduct supplier audit, and strengthen incoming inspection"

    # Training Issues
    elif "training" in issue:
        root_cause = "Insufficient employee training"
        action = "Conduct retraining, assess competency, and update training records"

    # Equipment Issues
    elif "equipment" in issue:
        root_cause = "Equipment malfunction or inadequate maintenance"
        action = "Perform maintenance, calibration review, and preventive maintenance assessment"

    # Documentation Issues
    elif "documentation" in issue:
        root_cause = "Documentation control weakness"
        action = "Revise procedures, implement document review process, and train employees"

    # Customer Complaints
    elif "complaint" in issue:
        root_cause = "Potential product or process quality issue"
        action = "Investigate complaint, assess risk, and implement CAPA"

    else:
        root_cause = "Further investigation required"
        action = "Use 5 Whys, Fishbone Diagram, or FMEA to determine root cause"

    return {
        "Root Cause": root_cause,
        "Recommended CAPA": action


issue = input("Enter issue description: ")

result = analyze_issue(issue)

print("\nAI-CAPA-Assistant Result")
print("------------------------")
print("Root Cause:", result["Root Cause"])
print("Recommended CAPA:", result["Recommended CAPA"])


# Example

issue = input("Enter quality issue: ")

result = analyze_issue(issue)

print("\nCAPA Analysis Result")
print("--------------------")
print("Root Cause:", result["Root Cause"])
print("Recommended CAPA:", result["Recommended CAPA"])
```
```
   # write your solution here

   Solution:
  Name: AI-CAPA-Assistant

  Purpose:
    AI-powered platform for managing Corrective and Preventive Actions (CAPA)
    and improving quality and regulatory compliance.

  Inputs:
    - Internal Audit Nonconformities
    - External Audit Findings
    - Customer Complaints
    - Supplier Nonconformities
    - Manufacturing Deviations
    - Product Defects
    - Regulatory Observations

  AI Functions:
    - Root Cause Analysis
    - Risk Assessment
    - CAPA Recommendations
    - Compliance Guidance
    - Documentation Support
    - Trend Analysis

  Regulatory Standards:
    - ISO 9001
    - ISO 13485
    - FDA 21 CFR Part 820
    - EU MDR

  Users:
    - Quality Engineers
    - Quality Managers
    - Regulatory Affairs Specialists
    - CAPA Coordinators
    - Auditors
    - Compliance Officers

  Benefits:
    - Faster Investigations
    - Reduced Manual Effort
    - Improved Consistency
    - Audit Readiness
    - Better Compliance
    - Continuous Improvement

  Vision:
    Become an intelligent quality and compliance assistant that helps
    organizations worldwide improve product quality, patient safety,
    and regulatory compliance through AI-driven decision support.


## Data sources and AI methods
Where does your data come from? Do you collect it yourself or do you use data collected by someone else?
## Data Sources and AI Methods

| Category | Description |
|-----------|-------------|
| Initial Data Collection | The initial dataset is collected, curated, and structured by the project founder based on professional experience in Quality Management Systems (QMS), CAPA processes, audit findings, and regulatory compliance requirements. |
| Customer Data (Future) | Internal Audit Findings |
| Customer Data | External Audit Nonconformities |
| Customer Data | CAPA Records |
| Customer Data | Customer Complaints |
| Customer Data | Supplier Nonconformities |
| Customer Data | Deviations |
| Customer Data | Risk Assessments |
| Customer Data | Quality Management Documents |
| Regulatory Data | ISO 9001 Requirements |
| Regulatory Data | ISO 13485 Requirements |
| Regulatory Data | FDA Regulations and Guidance |
| Regulatory Data | EU MDR Requirements |
| AI Method | Natural Language Processing (NLP) for analyzing audit findings, complaints, deviations, and CAPA records |
| AI Method | Machine Learning for identifying patterns and recommending corrective and preventive actions |
| AI Method | Retrieval-Augmented Generation (RAG) for compliance guidance using regulatory and quality knowledge bases |
| AI Method | Risk Analysis for assessing severity and impact of quality issues |
| AI Method | Predictive Analytics for detecting recurring problems and identifying future risks |
| Output | Root Cause Recommendations |
| Output | CAPA Recommendations |
| Output | Risk Assessments |
| Output | Compliance Guidance |
| Output | Audit-Ready Documentation |
| Target Industries | Medical Devices, Pharmaceuticals, Biotechnology, Manufacturing, Healthcare |
| Goal | Improve quality management, regulatory compliance, operational efficiency, and patient safety through AI-driven decision support |

## Challenges

What does your project _not_ solve? Which limitations and ethical considerations should be taken into account when deploying a solution like this?

## Challenges and Ethical Considerations

| Challenge | Explanation |
|------------|-------------|
| AI cannot replace humans | The system helps users make decisions but cannot replace experienced quality and regulatory professionals. |
| Recommendations may not always be correct | AI suggestions are based on available data and may sometimes be incomplete or inaccurate. |
| Good data is essential | If the input data is missing, incorrect, or outdated, the AI may provide poor recommendations. |
| Human review is required | Users must review and approve all root causes, risk assessments, and CAPA actions before implementation. |
| Data privacy and security | Organizations must protect sensitive company, customer, and audit information. |
| Different companies have different processes | CAPA and quality systems vary between organizations, so the solution may need customization. |
| Compliance responsibility remains with the company | The AI can support compliance activities, but the organization remains responsible for meeting regulatory requirements. |
| Risk of bias | AI may learn patterns from historical data that are not always the best or most objective solutions. |
| Transparency | Users should understand why the AI made a recommendation and be able to review the supporting information. |
| Continuous improvement needed | The AI model must be regularly updated, monitored, and validated to maintain accuracy and reliability. |

### What the solution does not solve

- It does not automatically close CAPAs without human approval.
- It does not replace auditors, quality engineers, or regulatory specialists.
- It does not guarantee regulatory compliance.
- It cannot solve problems when there is insufficient or poor-quality data.
- It cannot completely eliminate human errors or quality issues.

The goal of AI-CAPA-Assistant is to support and improve decision-making, not replace human expertise.
```

## What next?

How could your project grow and become something even more? What kind of skills, what kind of assistance would you  need to move on? 
```markdown
## What Next?

| Area | Future Development |
|--------|------------------|
| Product Growth | Expand AI-CAPA-Assistant from a CAPA tool into a complete AI-powered Quality Management System (QMS). |
| New Features | Add predictive analytics, trend analysis, risk management, audit management, complaint handling, supplier quality management, and regulatory intelligence. |
| Industry Expansion | Initially focus on medical devices and pharmaceuticals, then expand to manufacturing, aerospace, automotive, and other regulated industries. |
| System Integration | Integrate with existing QMS, ERP, and document management systems used by organizations. |
| Global Reach | Support organizations worldwide by incorporating international standards and regulations. |

### Skills Needed

- AI and Machine Learning development
- Software and cloud application development
- Data engineering and database management
- Cybersecurity and data privacy
- Regulatory and quality management expertise
- Product design and user experience (UX/UI)
- Sales and business development

### Assistance Needed

- Mentorship from AI and startup experts
- Access to quality and regulatory professionals for feedback
- Support in validating the solution with potential customers
- Technical support for AI model development and deployment
- Funding to develop and test the MVP
- Partnerships with organizations willing to pilot the solution
- Guidance on regulatory, legal, and data privacy requirements

### Long-Term Vision

The long-term goal is to create an intelligent quality and compliance assistant that helps organizations predict, prevent, and resolve quality issues before they become major problems. By combining AI with quality and regulatory expertise, the platform can improve compliance, reduce operational costs, enhance product quality, and ultimately contribute to better patient and customer outcomes worldwide.

## Acknowledgments

```markdown
## Acknowledgments

### Sources of Inspiration

This project was inspired by my professional experience in Quality Assurance, Quality Management Systems (QMS), Corrective and Preventive Actions (CAPA), regulatory compliance, and continuous improvement practices in regulated industries.

The project also draws inspiration from publicly available quality management standards and regulatory frameworks, including:

- ISO 9001 – Quality Management Systems
- ISO 13485 – Medical Devices Quality Management Systems
- FDA Quality System Regulation (QSR)
- EU Medical Device Regulation (EU MDR)
- Industry best practices for CAPA, Root Cause Analysis, Risk Management, and Continuous Improvement

### Original Work

The concept, project design, documentation, and initial dataset have been developed by the project creator.

No copyrighted code, datasets, images, or proprietary materials from third parties have been used without permission.

### Future Contributions

If external open-source software, datasets, images, or other materials are used in future versions of the project, proper attribution will be provided, including:

- Original creator or author
- Source of the material
- Applicable license (e.g., MIT, Apache 2.0, Creative Commons)
- Link to the original source when required

The project is committed to respecting intellectual property rights and open-source licensing requirements.
```

