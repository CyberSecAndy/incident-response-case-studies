# Incident Response Case Studies

Professional incident response case studies demonstrating real-world security investigations, threat analysis, and remediation procedures. This repository contains detailed IR reports that separate you from entry-level security analysts.

## 🎯 Project Overview

**Incident Response Case Studies** showcases professional-grade security investigations. Each case study demonstrates:

- ✅ Timeline analysis and event reconstruction
- ✅ Indicator of Compromise (IOC) extraction
- ✅ Root cause analysis
- ✅ MITRE ATT&CK technique mapping
- ✅ Impact assessment and severity determination
- ✅ Containment and eradication procedures
- ✅ Detection rule creation
- ✅ Lessons learned and recommendations

These are written like **real incident reports** that security teams and executives would read.

## 📚 Case Studies Included

### Case Study 1: Phishing Compromise & Lateral Movement
**Severity**: 🔴 **CRITICAL**

**What Happened**:
- User clicked phishing link
- Credential theft via malicious Office macro
- Attacker gained initial access
- Lateral movement to domain admin account
- Data exfiltration attempted

**Learning Outcomes**:
- Email investigation techniques
- Credential compromise detection
- Lateral movement analysis
- Threat hunting methodology
- Containment procedures

**Timeline**: Day 1 - Day 4 (76 hours)

---

### Case Study 2: Ransomware Deployment & Encryption
**Severity**: 🔴 **CRITICAL**

**What Happened**:
- Unpatched Windows vulnerability exploitation
- Lateral movement via Group Policy
- Ransomware deployment
- Shadow copy deletion
- Ransom demand sent

**Learning Outcomes**:
- Ransomware indicators
- Privilege escalation detection
- Defense evasion techniques
- Recovery procedures
- Prevention strategies

**Timeline**: Day 1 - Day 5 (97 hours)

---

### Case Study 3: Insider Threat - Data Exfiltration
**Severity**: 🟠 **HIGH**

**What Happened**:
- Disgruntled employee downloading files
- Unusual download patterns identified
- Large data transfer to cloud storage
- Attempted covering of tracks
- Employee terminated

**Learning Outcomes**:
- Behavioral analysis
- User activity monitoring
- Anomaly detection
- Data loss prevention
- Legal considerations

**Timeline**: Day 1 - Day 3 (64 hours)

---

### Case Study 4: Compromised Credentials - Account Takeover
**Severity**: 🟠 **HIGH**

**What Happened**:
- Leaked credentials from external breach
- Account takeover of admin account
- Unauthorized resource creation
- Cloud infrastructure compromise
- Lateral movement attempts

**Learning Outcomes**:
- Credential reuse risks
- Cloud security monitoring
- Suspicious activity patterns
- IAM investigation
- Multi-factor authentication benefits

**Timeline**: Day 1 - Day 2 (48 hours)

---

### Case Study 5: Malware Distribution - Trojan Deployment
**Severity**: 🔴 **CRITICAL**

**What Happened**:
- Malware delivery via trojanized installer
- Command & Control communication
- System compromise
- Credential harvesting
- Persistence mechanisms

**Learning Outcomes**:
- Malware analysis basics
- C2 detection
- Network indicators
- File system artifacts
- Remediation validation

**Timeline**: Day 1 - Day 4 (80 hours)

---

### Case Study 6: Advanced Persistent Threat (APT)
**Severity**: 🔴 **CRITICAL**

**What Happened**:
- Multi-stage sophisticated attack
- Living-off-the-land techniques
- Persistence via multiple mechanisms
- Data exfiltration over months
- APT attribution indicators

**Learning Outcomes**:
- Advanced attack patterns
- Attribution techniques
- Long-term intrusion analysis
- Strategic recommendations
- Executive communication

**Timeline**: Day 1 - Day 7+ (Ongoing)

---

## 🏗️ Repository Structure

```
incident-response-case-studies/
│
├── README.md                          (This file)
├── CASE-STUDY-TEMPLATE.md             (How to write case studies)
├── LICENSE
├── .gitignore
│
├── case-studies/
│   │
│   ├── 001-phishing-compromise/
│   │   ├── README.md                 (Executive summary)
│   │   ├── TIMELINE.md               (Event timeline)
│   │   ├── INVESTIGATION.md          (Detailed investigation)
│   │   ├── INDICATORS.md             (IOCs extracted)
│   │   ├── MITRE-MAPPING.md          (ATT&CK mapping)
│   │   ├── DETECTION.md              (Detection rules created)
│   │   ├── CONTAINMENT.md            (Response procedures)
│   │   ├── REMEDIATION.md            (Fix procedures)
│   │   ├── LESSONS-LEARNED.md        (Recommendations)
│   │   └── artifacts/                (PCAP, logs, screenshots)
│   │
│   ├── 002-ransomware-deployment/
│   │   └── (Same structure)
│   │
│   ├── 003-insider-threat/
│   │   └── (Same structure)
│   │
│   ├── 004-account-takeover/
│   │   └── (Same structure)
│   │
│   ├── 005-malware-trojan/
│   │   └── (Same structure)
│   │
│   └── 006-apt-campaign/
│       └── (Same structure)
│
├── resources/
│   ├── ir-playbook.md                (Incident response process)
│   ├── ioc-extraction-guide.md       (How to extract IOCs)
│   ├── timeline-analysis.md          (Timeline techniques)
│   ├── root-cause-analysis.md        (RCA methodology)
│   └── executive-reporting.md        (How to report to leadership)
│
└── templates/
    ├── incident-summary-template.md
    ├── timeline-template.md
    ├── ioc-template.md
    └── executive-summary-template.md
```

## 🚀 Quick Start (20 minutes)

### 1. Read the Executive Summary
Start with **Case Study 1: Phishing Compromise**:
- `case-studies/001-phishing-compromise/README.md`
- 5-minute read
- Understand incident at high level

### 2. Review the Timeline
- `case-studies/001-phishing-compromise/TIMELINE.md`
- Follow events chronologically
- Understand attack progression

### 3. Study the Investigation
- `case-studies/001-phishing-compromise/INVESTIGATION.md`
- See investigative techniques
- Learn evidence collection
- Understand analysis methodology

### 4. Extract IOCs
- `case-studies/001-phishing-compromise/INDICATORS.md`
- See what indicators were found
- Understand IOC format
- Learn extraction techniques

### 5. Map to MITRE ATT&CK
- `case-studies/001-phishing-compromise/MITRE-MAPPING.md`
- Connect to threat framework
- Understand attacker techniques
- Learn classification system

## 📖 Learning Path

### Beginner (First Week)
1. Read CASE-STUDY-TEMPLATE.md (understand case study format)
2. Study Case Study 1 (phishing - most common)
3. Focus on: Timeline, IOCs, MITRE mapping
4. Read: Executive reporting guide
5. Practice: Extract IOCs from your own environment

### Intermediate (Second Week)
1. Study Cases 2-4 (ransomware, insider, account takeover)
2. Learn: Different incident types and patterns
3. Focus on: Root cause analysis and containment
4. Practice: Write timeline analysis
5. Analyze: Detection rules that would have caught each

### Advanced (Third+ Weeks)
1. Study Cases 5-6 (malware, APT)
2. Learn: Advanced attack patterns
3. Focus on: Attribution and strategic recommendations
4. Practice: Write complete incident report
5. Create: Detection/hunting rules for each case

## 📋 Case Study Components

Each case study includes 8 sections:

### 1. **README.md** - Executive Summary
- Incident overview (100-150 words)
- Key dates and timeline
- Severity and impact
- Key findings summary
- **Audience**: Executives, managers, team leads

### 2. **TIMELINE.md** - Event Reconstruction
- Chronological event list
- Timestamps and evidence
- System progression
- Attack stages
- **Purpose**: Understand incident flow

### 3. **INVESTIGATION.md** - Detailed Analysis
- Investigation methodology
- Evidence collection
- Analysis process
- Key discoveries
- Investigator notes
- **Purpose**: Learn investigation techniques

### 4. **INDICATORS.md** - IOC Extraction
- File hashes (MD5, SHA1, SHA256)
- IP addresses (internal/external)
- Domain names
- Registry keys modified
- Process names and command lines
- **Format**: Machine-readable for security tools

### 5. **MITRE-MAPPING.md** - ATT&CK Framework
- Techniques used by attacker
- Tactics (Initial Access, Execution, etc.)
- Sub-techniques
- Evidence mapping
- **Purpose**: Classify using industry standard

### 6. **DETECTION.md** - Detection Rules
- Rules that would have detected incident
- Splunk SPL examples
- Elastic KQL examples
- Sigma rules
- **Purpose**: Learn detection engineering

### 7. **CONTAINMENT.md** - Response Procedures
- Immediate containment steps
- System isolation
- Access revocation
- Evidence preservation
- **Purpose**: Learn response procedures

### 8. **REMEDIATION.md** - Recovery Steps
- System cleanup
- Patch procedures
- Configuration hardening
- Data recovery
- Validation procedures
- **Purpose**: Return to normal operations

## 🎯 Key Learning Outcomes

After completing these case studies, you will:

### Investigation Skills
- ✅ Reconstruct attack timelines
- ✅ Extract and format IOCs
- ✅ Correlate system events
- ✅ Identify root causes
- ✅ Preserve forensic evidence

### Analysis Skills
- ✅ Map to MITRE ATT&CK framework
- ✅ Assess incident severity
- ✅ Understand attack patterns
- ✅ Identify attacker motivation
- ✅ Perform attribution analysis

### Response Skills
- ✅ Develop containment strategies
- ✅ Create remediation procedures
- ✅ Validate fixes
- ✅ Prevent recurrence
- ✅ Document lessons learned

### Communication Skills
- ✅ Write executive summaries
- ✅ Present findings to leadership
- ✅ Explain technical issues to business
- ✅ Document procedures
- ✅ Create actionable recommendations

## 🔗 Integration with Other Projects

This project works with:

**Uses Data From**:
- 🔴 **Home SOC Lab** - Simulates incidents you investigate
- 🔴 **Detection Rule Engineering** - Rules that detect these incidents
- 🔴 **SIEM Detection & Threat Hunting** - Tools used for investigation

**Feeds Into**:
- 🟢 **Malware Traffic Analysis** - Network analysis during incidents
- 🟢 **SOC Automation Scripts** - Automates IOC collection and reporting

## 📊 Case Study Statistics

| Case Study | Type | Severity | Duration | Complexity |
|-----------|------|----------|----------|-----------|
| **001: Phishing** | Initial Access | 🔴 CRITICAL | 76 hours | Medium |
| **002: Ransomware** | Impact | 🔴 CRITICAL | 97 hours | High |
| **003: Insider Threat** | Exfiltration | 🟠 HIGH | 64 hours | Medium |
| **004: Account Takeover** | Credential Access | 🟠 HIGH | 48 hours | Medium |
| **005: Malware Trojan** | Execution | 🔴 CRITICAL | 80 hours | High |
| **006: APT Campaign** | Multi-stage | 🔴 CRITICAL | 7+ days | Very High |

## 🛠️ Tools & Technologies

### Investigation Tools
- **Splunk** - Log analysis and SIEM
- **Elastic Stack** - Alternative SIEM
- **Wireshark** - Network analysis
- **FTK Imager** - Forensic imaging
- **Volatility** - Memory analysis
- **Autopsy** - Digital forensics

### Analysis Tools
- **MITRE ATT&CK** - https://attack.mitre.org/
- **AlienVault OTX** - Threat intelligence
- **VirusTotal** - File analysis
- **Hybrid Analysis** - Malware sandbox
- **Shodan** - Network reconnaissance

### Reporting Tools
- **Markdown** - Documentation
- **Mermaid** - Diagram creation
- **PlantUML** - Architecture diagrams

## 📚 Resources & References

### Incident Response Framework
- **NIST Cybersecurity Framework** - https://www.nist.gov/cyberframework
- **SANS IR Methodology** - Preparation, Detection, Containment, Eradication, Recovery, Post-Incident
- **ISO/IEC 27035** - Information Security Incident Management

### MITRE Framework
- **ATT&CK Matrix** - https://attack.mitre.org/
- **Threat Reports** - Real-world attack examples
- **Technique Descriptions** - Detailed technique information

### Forensics & Analysis
- **SANS Forensics Whitepaper** - Digital forensics procedures
- **Volatility Documentation** - Memory analysis techniques
- **Wireshark Guides** - Network traffic analysis

## ❓ Frequently Asked Questions

### Q: What makes a good incident report?
**A**: 
- ✅ Clear timeline of events
- ✅ Extracted IOCs ready for deployment
- ✅ Root cause clearly identified
- ✅ MITRE ATT&CK mapping
- ✅ Specific remediation steps
- ✅ Preventive recommendations
- ✅ Executive summary

### Q: How do I extract IOCs?
**A**: 
1. **File Hashes** - Hash any suspicious files (MD5, SHA256)
2. **IP Addresses** - Document source/destination IPs
3. **Domain Names** - Extract queried domains
4. **Registry Keys** - Document modified registry paths
5. **Process Names** - Capture parent/child processes
6. **Filenames** - Document suspicious file paths

### Q: How do I map to MITRE ATT&CK?
**A**: 
1. Review case study evidence
2. Visit https://attack.mitre.org/
3. Find techniques matching observed behavior
4. Document tactic and technique
5. Link evidence to technique
6. Create correlation map

### Q: How should I present to executives?
**A**: 
- **Keep it short** - 1-2 pages maximum
- **Executive summary first** - 3-5 key points
- **Business impact** - Money, data, operations
- **Actions taken** - Containment, eradication
- **Prevention** - How to prevent future incidents
- **No jargon** - Explain technical terms in business terms

### Q: Can I contribute case studies?
**A**: Yes! See CONTRIBUTING.md for guidelines on submitting your own case studies.

## 🎓 Advanced Topics

### Forensic Analysis
- Disk forensics and file carving
- Memory analysis and volatility
- Event log reconstruction
- Registry analysis
- Browser forensics

### Threat Intelligence
- IOC collection and enrichment
- Threat actor attribution
- Campaign tracking
- Infrastructure analysis
- TTPs (Tactics, Techniques, Procedures)

### Advanced Incident Response
- Multi-stage attack analysis
- Supply chain compromise
- Insider threat investigation
- Nation-state attribution
- Long-term intrusion analysis

## 📈 Portfolio Impact

This project demonstrates:
- 🔴 **Professional Maturity** - Real incident response experience
- 🔴 **Investigative Skills** - Ability to analyze complex incidents
- 🔴 **Technical Depth** - Understanding of attack patterns
- 🔴 **Communication** - Can explain technical issues to executives
- 🔴 **Incident Response** - Complete IR workflow knowledge

## 📞 Support & Troubleshooting

### Understanding Timelines
- Use chronological order
- Include exact timestamps
- Link evidence to events
- Show cause-and-effect
- Highlight key decisions

### Extracting IOCs
- Be thorough and complete
- Use standard formats
- Document sources
- Validate hash formats
- De-duplicate indicators

### MITRE Mapping
- Visit attack.mitre.org
- Read technique descriptions
- Match to case evidence
- Document reasoning
- Create visual mapping

## 🤝 Contributing

To contribute incident case studies:

1. Create folder: `case-studies/NNN-incident-name/`
2. Follow template structure (8 files)
3. Include real or realistic scenario
4. Document thoroughly
5. Add evidence artifacts
6. Submit pull request

See **CONTRIBUTING.md** for detailed guidelines.

## 📄 License

This project is licensed under the **MIT License** - see LICENSE file for details.

## 🚀 Next Steps

1. **Read CASE-STUDY-TEMPLATE.md** - Understand case study structure
2. **Start with Case Study 1** - Phishing compromise (most common)
3. **Study each component** - Timeline, IOCs, MITRE mapping
4. **Analyze detection rules** - What would have caught this?
5. **Create your own case study** - Document a real or simulated incident

---

## 📊 Project Statistics

- **Total Case Studies**: 6 complete investigations
- **Investigation Depth**: 8 detailed components per case
- **Learning Time**: 25-35 hours for complete mastery
- **Difficulty Level**: Intermediate to Advanced
- **Prerequisites**: Basic security knowledge, SIEM familiarity

---

**Status**: 🟢 Production Ready  
**Last Updated**: 2026-05-20  
**Maintained By**: CyberSecAndy  

**Master Incident Response! 🚀**

Start with [Case Study 1: Phishing Compromise](case-studies/001-phishing-compromise/README.md) →