---
title: Security & Compliance Path
description: Role-based onboarding for Claude Code security tools
parent: Start Here
nav_order: 2
---

# Start Here: Security & Compliance Path

Choose the path that matches your role. Each path takes 5 minutes to set up and includes your first hands-on example.

---

## Path 1: DPO / Privacy Officer

**Goal:** Audit applications for GDPR compliance and extract policy documents.

### Install Commands

```bash
/plugin install gdpr-auditor@security-compliance-marketplace
/plugin install docx-smart-extractor@security-compliance-marketplace
```

### First Run Example

**Prompt:**
```
Audit my application for GDPR compliance. Here's the overview:
- Personal data: user emails, names, phone numbers
- Retention: 3 years
- Data processors: AWS for storage, Stripe for payments
- User consent: opt-in email subscription
```

### Expected Output

Compliance report including:
- EU regulation Article references (Articles 5, 6, 13, 25, 32)
- Risk assessment with specific violations
- Remediation steps for each finding
- Required documentation checklist

**Result:** Framework-compliant GDPR audit ready for legal review in 2-3 minutes.

---

## Path 2: CISO / Security Manager

**Goal:** Generate security policies aligned with compliance frameworks.

### Install Commands

```bash
/plugin install cybersecurity-policy-generator@security-compliance-marketplace
/plugin install security-report-builder@security-compliance-marketplace
```

### First Run Example

**Prompt:**
```
Generate an Information Security Policy for a 200-person healthcare company.
Include: ISO 27001, SOC 2, HIPAA considerations, and incident response procedures.
```

### Expected Output

Policy documents mapped to frameworks:
- Information Security Policy (ISO 27001 Annex A controls)
- Data Protection & Privacy Policy (HIPAA + SOC 2 requirements)
- Incident Response Procedures (11 defined scenarios)
- Risk Assessment Template
- Security Control Matrix

**Result:** Enterprise-ready policy documents with compliance framework cross-references in 5 minutes.

---

## Path 3: Security Engineer

**Goal:** Scan plugins and applications for vulnerabilities and generate incident playbooks.

### Install Commands

```bash
/plugin install plugin-security-checker@security-compliance-marketplace
/plugin install incident-response-playbook-creator@security-compliance-marketplace
```

### First Run Example

**Prompt:**
```
Scan this plugin directory for security vulnerabilities: ./my-plugin
Include MITRE ATT&CK mapping and dependency analysis.
```

### Expected Output

Security scan results:
- 91 detection agents scanning for vulnerabilities
- MITRE ATT&CK / ATLAS framework mapping
- Dependency risk assessment
- CWE classification with severity levels
- Remediation guidance for each finding

**Result:** Comprehensive vulnerability scan with threat context in 3-4 minutes.

---

## Path 4: DevOps / Compliance Analyst

**Goal:** Extract and analyze compliance frameworks and reports from PDFs and spreadsheets.

### Install Commands

```bash
/plugin install pdf-smart-extractor@security-compliance-marketplace
/plugin install xlsx-smart-extractor@security-compliance-marketplace
```

### First Run Example

**Prompt:**
```
Extract and analyze this compliance framework PDF: ./nist-csf.pdf
Create a structured analysis with control mappings and implementation guidance.
```

### Expected Output

Extracted content with:
- Structured framework content (NIST CSF categories, functions, categories)
- Control mappings to your infrastructure
- Implementation status tracking
- Cross-reference matrix to other frameworks (ISO 27001, CIS Controls)
- 12-103x token reduction with intelligent caching

**Result:** Compliance data extracted and cached for future queries in 2 minutes.

---

## What's Next?

After setting up your path:

1. **DPO/Privacy Officer:** Read the [GDPR Auditor Guide](gdpr-auditor) for detailed policy recommendations
2. **CISO/Security Manager:** Explore [Security Report Builder](security-report-builder) for stakeholder reporting
3. **Security Engineer:** Check [Plugin Security Checker](plugin-security-checker) advanced scanning options
4. **DevOps/Compliance Analyst:** Learn about [Smart Extractors Caching](pdf-smart-extractor) for enterprise workflows

---

## Need Help?

- Installation issues? See [Getting Started: Installation](Getting-Started:-Installation)
- Command not working? Check [Troubleshooting](Troubleshooting)
- Want to explore other plugins? Browse [All Plugins](Plugins)
