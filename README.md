# Canvas LMS Data Exfiltration Analysis

A case study of the May 2026 ShinyHunters breach of Instructure's Canvas LMS: attack path, timeline, containment failures, and what higher-ed IT should take from it.

**Read the full report:** [Canvas-LMS-Data-Exfiltration-Analysis.pdf](https://github.com/dhruvbhatia2701/Canvas-LMS-Hack-Analysis-Report/blob/main/Canvas%20LMS%20Data%20Exfiltration%20Analysis.pdf)

---

In late April 2026, ShinyHunters breached Instructure's Canvas LMS and exfiltrated an estimated 3.56 TB of data — student IDs, email addresses, private faculty–student messages — across roughly 8,809 claimed institutions. Access came through the Free-For-Teacher program, where self-provisioned production tenants shared back-end infrastructure with paid institutional tenants and were onboarded with almost no verification.

Instructure detected the intrusion on 29 April and revoked access. The group returned on 7 May, took Canvas offline during final exams, and replaced login pages with a ransom notice.

**Key facts**

| | |
|---|---|
| Actor | ShinyHunters |
| Window | 25 April – 7 May 2026 |
| Data | ~3.56 TB (Instructure); 3.65 TB claimed |
| Access vector | Free-For-Teacher provisioning |
| Outcome | Settlement, program retired, class action filed |

**Four findings**

1. Free-tier onboarding inherits production trust while skipping production checks.
2. "Contained" is not "eradicated" — every credential class must rotate before closure.
3. Silence after a second breach costs more than the breach.
4. Stolen private messages make follow-up phishing indistinguishable from legitimate mail.

**Contents:** Introduction · ShinyHunters background and TTPs · Instructure background · The incident · Lessons Learned · Conclusion · References

## Sources

- [Wikipedia — 2026 Canvas data breach](https://en.wikipedia.org/wiki/2026_Canvas_data_breach)
- [Bitdefender — Technical Advisory](https://www.bitdefender.com/en-us/blog/businessinsights/technical-advisory-shinyhunters-breach-instructure-canvas-lms)
- [Reed Smith — Key developments and action items](https://www.reedsmith.com/articles/canvasinstructure-cyberattack-key-developments-and-action-items-for-higher-education-institutions/)
- [Inside Higher Ed — Instructure Pays Ransom](https://www.insidehighered.com/news/tech-innovation/administrativetech/2026/05/11/instructure-pays-ransom-canvas-hackers)
- [Protos Labs — Full intelligence report](https://www.protoslabs.io/resources/shinyhunters-canvas-incident-full-report-may-2026)
- [Federal Student Aid — Technology Security Alert](https://fsapartners.ed.gov/knowledge-center/library/electronicannouncements/2026-05-12/technology-security-alert-ongoing-cybersecurity-incident-involving-canvas-learning-management-system-updated-may-29-2026)
- [Cyber Magazine — Why did Instructure pay?](https://cybermagazine.com/news/canvas-hack-why-did-instructure-pay-ransom-toshinyhunters)

---

Bhatia, Dhruv (2026). *Canvas LMS Data Exfiltration Analysis.*
