# Clinical Safety Case Report for Endocrinologist mobile app

## Document Controls

| Version control                                                                                                                                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The revisions of this document are managed in the Git version control system and are visible by reviewing the Git commit log |

| Reviewers        |                                                                   |
| ---------------- | ----------------------------------------------------------------- |
| Dr Simon Chapman | Lead Developer, Consultant Paediatrician, Clinical Safety Officer |

| Approvers     |                         |
| ------------- | ----------------------- |
| Dr Simon Chapman | Clinical Safety Officer |

## Introduction

The purpose of the DCB0129 Clinical Safety Case Report is to describe the clinical safety processes and assurances applied to Endocrinologist in its manufacture. In deployment or implementation, a further DCB0160 clinical safety case will be required.

## System Definition / Overview

The Endocrinologist consists of a suite of software tools which together enable the calculation and display of important clinical calculations specific to paediatric endocrinologists caring for children and young people under the age of 18y with endocrine conditions.

For the purposes of this Safety Case, the principal components are:

## Intended Use

Endocrinologist is intended to be used by clinicians working in paediatric endocrinology

!!! warning "DISCLAIMER"
    **If the software published here is used and deployed by users other than Eatyourpeas Ltd. no responsibility can be accepted for the quality or accuracy of the results produced**

The intended user of Endocrinologist is a healthcare professional with sufficient training and knowledge to be able to understand the meaning of the values produced by the app or charts displayed. Lay members of the public are unlikely to have the understanding of the calculations to operate or interpret the results independently. Parents of children seen by paediatric endocrinologists may freely use the app but the interpretation of results remains a clinician task.

Results of any calculations produced by Endocrinologist are only **one** of numerous sources of information available to a clinician when assessing a patient. They do not in themselves provide a diagnosis and can only be helpful as **part** of a full assessment of the patient. Clinicians must actively seek other confirmatory evidence for conclusions reached.

Although the utmost care has been taken during the design and delivery of Endocrinologist, Eatyourpeas accept no responsibility for clinical errors made where the application has been misinterpreted or an operator of insufficient training has used them wrongly.

## Clinical Risk Management System

A full description of the Clinical Risk Management System in place at Eatyourpeas Ltd is detailed in the section on [Clinical Risk Management System](clinical-risk-mgmt-system.md).

Clinical safety and risk management are well-embedded within the culture of Eatyourpeas Ltd.

The Clinical Risk Management File is currently maintained by the [Clinical Safety Officer](clinical-risk-mgmt-plan/#clinical-safety-officer), and contains all the relevant documentation related to the clinical safety of Endocrinologist.

The Clinical Safety Officer (CSO) is responsible for clinical safety of Endocrinologist, through the application of clinical risk management procedure. The CSO is a suitably qualified and experienced clinician who holds current registration with their relevant professional body and has had appropriate training for this role. In Eatyourpeas Ltd the CSO role is held by one of the lead developers.

## Clinical Risk Analysis

Hazard Identification Workshops will be held, involving the Clinical Safety Officer, the Development team, and clinicians, at which hazards affecting the Endocrinologist will be discussed and the risk levels identified.

## Hazard Log

A [Hazard Log](hazard-log.md) has been established using GitHub Issues as a mechanism for logging the Hazard, quantifying risk severity and likelihood and overall risk level. Steps are taken to reduce and mitigate risks down to acceptable levels, using the DCB0129 definitions for acceptability.

More detail of the individual risks and descriptions of the pre- and post-mitigation risk levels are within the text of each of the Hazards in the Hazard Logs.

---

### Hazard: Unavailability of the Endocrinologist application

#### Description of initial Risk and mitigation steps


The Project Board felt the unavailability of the API would be unlikely to cause any form of harm to a patient because there are immediately available fallback methods such as manual calculation on printed paper charts.

#### Severity

Minor

#### Likelihood

Medium

#### Residual Risk Level

#### Outcome

                                    |                      | Level 1 - Acceptable  |

| |  | Level 1 - Transferred |
| 

---

### Hazard: ...

#### Description of initial Risk and mitigation steps

#### Severity

#### Likelihood

#### Residual Risk Level

#### Outcome

---

### Hazard: ...



#### Description of initial Risk and mitigation steps

#### Severity

Major

#### Likelihood

Very Low

#### Residual Risk Level

#### Outcome

---

### Hazard: ...

#### Description ....

#### Severity

#### Likelihood

#### Residual Risk Level

#### Outcome

---

## Test Issues

There are no outstanding test issues from a DCB0129 standpoint. Implementers will be expected to conduct their own User Acceptance Testing as part of development and roll-out of their solution, and their feedback may inform future development of the Endocrinologist.

## Summary Safety Statement

This document recommends that Endocrinologist is suitable for clinical deployment and use, subject to further DCB0160 clinical risk management.

## Quality Assurance and Document Approval

This document is currently written by the CSO  who have undergone the necessary training on clinical safety in Healthcare IT systems. The other activities which support the creation of this document include the hazard identification workshops.

This report is then reviewed by the Deputy Clinical Safety Officer before a recommendation is made.
