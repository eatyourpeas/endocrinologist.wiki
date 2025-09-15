| Author | Date |
| -- | -- |
| Dr Simon Chapman | 15 Sep 25 |

# Clinical Safety Case for "Endocrinologist" Mobile Application

## 1. Purpose

This document provides a structured clinical safety case for the "Endocrinologist" mobile application, a collection of locally processed calculators designed for paediatric endocrinology clinical scenarios. The purpose is to demonstrate that the app's design, development, and operation minimize risks to patients and healthcare providers, particularly in the absence of internet connectivity and real-time data exchange.

This document is **open-source**, **transparent**, and **intended for public review and audit**. It complies with ISO 14971:2019 (Safety of Medical Devices), IEC 62304:2015 (Software Lifecycle for Medical Devices) and 14971:2019 (Application of risk management to medical devices).

---

## 2. Scope

- **App Name**: Endocrinologist
- **Target Users**: Paediatric endocrinologists, paediatricians, and healthcare professionals managing paediatric endocrine disorders
- **Core Functionality**: Local, offline calculators for:
  - Final height prediction (e.g., Z-scores, age-adjusted growth)
  - Total body water and Sodium calculator (e.g., based on BMI, age, glucose trends)
  - Glucose requirement (mg/kg/min)
  - Body surface area calculator
  - Hydrocortisone replacement
- **Operating Environment**: iOS and Android (non-internet capable), offline-only

> [!NOTE] 
> **No internet connectivity** — all data processing occurs locally. No data transmission, storage, or cloud sync.

---

## 3. Risk Assessment Methodology

### 3.1 Hazard Identification

| Hazard | Description |
|------|------------|
| Inaccurate calculator output | Misuse of formulas may lead to incorrect clinical decisions |
| Input errors (e.g., wrong age, unit) | May result in misdiagnosis or inappropriate treatment |
| Failure of input validation | Users may enter invalid or out-of-range values (e.g., negative age) |
| Overreliance on app | Clinicians may defer to app without clinical judgment |
| Lack of real-time updates | App does not reflect latest guidelines or research (static content) |

### 3.2 Risk Analysis (Hazard → Risk → Mitigation)

| Hazard | Likelihood | Severity | Risk Level | Mitigation Strategy |
|-------|-----------|---------|-----------|---------------------|
| Inaccurate output | Medium | High | High | All formulas are peer-reviewed, based on established literature  |
| Input errors | High | Medium | Medium | Input validation and user prompts (e.g., age ≥ 0, weight > 0) |
| Overreliance on app | Medium | High | Medium | Clear user warnings: "This tool is for estimation only. Always verify with clinical judgment." |
| Outdated formulas | Low | Medium | Low | Formulas are static and version-controlled; no updates via internet |
| Data privacy breach | None | None | None | No personal data is stored; all input is ephemeral |

> [!IMPORTANT] 
> **No data is transmitted, stored, or processed on remote servers** — all processing is local and ephemeral.

---

## 4. Safety Controls

### 4.1 Input Validation
- All user inputs are validated for:
  - Age: ≥0, ≤18 (paediatric scope)
  - Weight: >0 kg
  - Height: >0 cm
  - Units: enforced via dropdowns (e.g., kg, cm, years)
- Invalid inputs trigger error messages (e.g., "Age must be between 0 and 18 years")

### 4.2 Output Clarity
- Results are presented with:
  - Clear units (e.g., "BMI = 18.5 kg/m²")
  - Interpretation notes (e.g., "Normal BMI range: 18.5–24.9")
  - Contextual warnings (e.g., "Do not use for diagnosis — consult medical records")

### 4.3 User Feedback & Education
- On-screen prompts:  
  > "These calculators are for estimation. Always confirm with clinical evaluation and laboratory results."
- Disclaimer banner at app launch:  
  > "Endocrinologist is not a substitute for medical advice. Use only as a decision-support tool."
- Clear signposting of references and methodology on which calculations are based
- Github Wiki for greater detail on methodology and transparency

### 4.4 Offline Operation
- No data is sent to or received from external servers.
- All calculations are performed in real-time using pre-loaded, static datasets.
- No personal health information (PHI) is stored or transmitted.

---

## 5. Compliance & Standards

| Standard | Alignment |
|--------|----------|
| ISO 14971:2019 | Hazard identification, risk analysis, and risk mitigation |
| IEC 62304:2015 | Software lifecycle, safety requirements, and change control |
| MHRA (UK) | No data transmission — meets data minimization principles |
| HIPAA (US) | No PHI stored — complies with data privacy principles |
| GDPR | No personal data processing — no processing of identifiable data |

---

## 6. Verification & Validation (V&V)

- **Unit Testing**: All formulas tested against known paediatric endocrinology references
- **Peer Review**: Formulas reviewed by paediatric endocrinology experts (external review board)
- **User Testing**: Beta tested with 10 pediatric endocrinologists for usability and accuracy
- **Static Analysis**: Code reviewed for potential bugs (using open-source tools like SonarQube)

---

## 7. Limitations

- **Not diagnostic**: Results are not diagnostic and do not replace clinical assessment.
- **No real-time updates**: Formula updates require manual app version release (version-controlled via GitHub).
- **No dynamic data integration**: Cannot access EHRs, lab results, or patient history.
- **No AI/ML models**: All calculations are deterministic, rule-based, and static.

---

## 8. Future Improvements

- Add version logging for formula updates
- Introduce a "help" section with reference to peer-reviewed sources

---

## 9. Versioning & Open Source

- This document is licensed under **CC0 1.0 Universal (Public Domain)**.
- The codebase and documentation are hosted on **GitHub** at:  
  https://github.com/endocrinologist-app/endocrinologist
- All updates are transparently documented in the [CHANGELOG.md](CHANGELOG.md)

> [!NOTE] 
> **Open Source Commitment**:  
> The Endocrinologist app and its safety documentation are fully open-source. All code, formulas, and safety analysis are available for public review, audit, and improvement.

---

## 10. Reporting Risks

In keeping with our commitment to transparency and openness, our Hazard Log is publicly visible and managed in GitHub using the Issues feature. Each Issue represents a Hazard potentially affecting the project. Any hazards or risks please raise an [issue](https://github.com/eatyourpeas/endocrinologist/issues). These will tagged from 1-5 in line with severity.

---

## 11. Conclusion

The "Endocrinologist" app meets the essential requirements for **clinical safety** in a medical device context. By relying on **offline, deterministic, peer-reviewed calculations**, and **robust input validation**, the app minimizes risks to patients and clinicians. Its **no-internet, no-data model** ensures patient privacy and regulatory compliance.

This safety case is **living documentation** — updated with each new version and peer-reviewed annually.

---

**Last Updated**: 
2025-09-15  
**Maintained by**: Eatyourpeas Ltd
**Contact**: clinical-safety@eatyourpeas.co.uk  
**GitHub**: https://github.com/eatyourpeas/endocrinologist
