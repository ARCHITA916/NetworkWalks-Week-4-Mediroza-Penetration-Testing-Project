# Week 4 – Mediroza Web Assessment & PDF Security Review

## Overview
This repository contains screenshot evidence from my Week 4 cybersecurity lab work on the **Mediroza** training environment. The work focused on reviewing the website's publicly visible pages, observing the patient-portal workflow, and examining password protection on sample PDF reports.

> **Lab scope:** This is documented as an authorized training exercise in a controlled environment. The screenshots included here are redacted copies. Patient-style details, report contents, extracted hashes, and recovered passwords are intentionally obscured.

## Objectives
- Review the Mediroza website pages and document the visible application structure.
- Observe the patient portal login and sample report listing.
- Examine the password-protection status of sample PDF files.
- Demonstrate, in the lab environment, why weak PDF passwords are vulnerable to dictionary-based guessing.
- Verify that the sample PDFs could be opened after the lab password test.

## Tools and Environment
- Kali Linux running in a virtual machine
- Firefox browser
- NetworkWalks Hash Calculator
- NetworkWalks Dictionary Attack Lab
- Mediroza training website and sample PDF reports

## Workflow and Screenshot Evidence

### 1. Lab environment
Kali Linux was used as the assessment environment for the Week 4 activities.

![Kali Linux lab environment](screenshots/01-kali-lab-environment.webp)

### 2. Website review

#### 2.1 About page
Reviewed the About page and noted the visible organization information and website content.

![Mediroza About page](screenshots/02-about-page.webp)

#### 2.2 Doctors page
Reviewed the Doctors page and its displayed specialist information.

![Mediroza Doctors page](screenshots/03-doctors-page.webp)

### 3. Patient portal review

#### 3.1 Patient portal login
Observed the patient portal login interface.

![Patient portal login](screenshots/04-patient-portal-login.webp)

#### 3.2 Lab reports listing
Reviewed the portal page showing the available sample laboratory reports. Patient-style details have been obscured in this repository copy.

![Patient lab reports](screenshots/05-patient-lab-reports.webp)

### 4. PDF password-protection assessment

#### 4.1 Hash extraction
Used the NetworkWalks Hash Calculator to inspect a sample password-protected PDF and obtain a compatible hash representation for the lab exercise. The hash is redacted from the public evidence.

![PDF hash extraction](screenshots/06-pdf-hash-extraction.webp)

#### 4.2 Dictionary-based password test – sample PDF 1
Ran the provided dictionary-attack lab against the sample PDF hash. The recovered password and hash output are intentionally hidden.

![Dictionary test for sample PDF 1](screenshots/07-dictionary-test-pdf1.webp)

#### 4.3 Dictionary-based password test – sample PDF 2
Repeated the controlled lab test with another sample PDF. The recovered password and hash output are intentionally hidden.

![Dictionary test for sample PDF 2](screenshots/08-dictionary-test-pdf2.webp)

### 5. PDF access validation

After the lab password tests, the sample PDFs were opened to confirm that the password-protection workflow had been tested successfully. The report contents and patient-style information are redacted.

![Sample PDF 1 opened](screenshots/09-validated-pdf1-access.webp)

![Sample PDF 2 opened](screenshots/10-validated-pdf2-access.webp)

## Key Learning Outcomes
- Identified the main public-facing pages and patient-portal entry point of the training website.
- Observed how password-protected PDF reports are presented to portal users.
- Learned that weak or predictable passwords can put protected documents at risk.
- Practised handling PDF hash output and interpreting the result of a controlled dictionary-based password test.
- Recognized the importance of protecting sensitive report data and avoiding the publication of credentials, hashes, or private records.

## Security Recommendations
- Use long, unique, randomly generated passwords for protected documents.
- Avoid common words, predictable number sequences, and reused passwords.
- Share document passwords through a separate, trusted communication channel.
- Limit access to patient reports using appropriate authentication and authorization controls.
- Avoid exposing real patient information, hashes, or recovered passwords in public repositories.
- Use synthetic data for demonstrations and redact evidence before publishing it.

## Evidence and Privacy Note
The screenshots in `screenshots/` are arranged in workflow order. Redaction has been applied to the report details, hash output, and recovered password areas. Keep the original unredacted screenshots private and do not commit them to a public repository.

## Disclaimer
This documentation is for cybersecurity learning and authorized lab assessment only. Do not test password recovery or access controls on documents, accounts, or systems without explicit permission.
