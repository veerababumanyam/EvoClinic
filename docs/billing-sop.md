# Billing SOP — Laboratory Billing Process

Purpose

This Standard Operating Procedure (SOP) documents the end-to-end laboratory billing process for EvoClinic. It expands the high-level "Ten Essential Steps" into actionable procedures, data requirements, integrations, roles, KPIs, and audit controls.

Scope

Applies to registration staff, lab operators, billing clerks, billing managers, revenue cycle teams, and integrations engineers. Covers inpatient/outpatient billing, payer-submitted claims, and reconciliation processes.

Roles & responsibilities

- Registration Clerk: collects demographics and insurance information.
- Eligibility Checker / Front-desk: runs eligibility checks and records coverage details.
- Lab Technician / Order Entry: ensures physician orders are captured accurately.
- Medical Coder: assigns CPT/ICD codes and ensures proper linkage.
- Result Author / Clinician: finalizes and signs reports.
- Billing Clerk: prepares and submits claims, posts payments.
- AR Specialist: handles denials, appeals and follow-ups.
- Billing Manager: oversees KPIs, reconciliations, and audit readiness.
- Integration Engineer: maintains EDI, eligibility API, and EHR interfaces.

Pre-requisites & systems

- Primary systems: EHR/EMR (orders), LIMS (results), Billing / RCM module, Accounting/ERP
- Integrations: Eligibility API (real-time), Clearinghouse / EDI gateway, Bank feeds for reconciliation
- Standards: EDI X12 (837/835), HL7/FHIR for clinical interfaces, CPT/ICD-10 code sets

Detailed step-by-step procedures

1. Patient registration and information gathering
   - Required fields: full name, DOB, sex, address, phone, email, national ID, primary insurance payer name, policy number, group number, subscriber name, subscriber DOB, relationship.
   - Verify ID where required. Scan/store IDs per policy.
   - Save payer mapping (payer code) used by the billing engine.

2. Verify patient eligibility and benefits
   - Trigger eligibility check via integrated API when order is created or at check-in.
   - Record eligibility response fields: active flag, effective/termination dates, co-pay, deductible, covered services, prior-authorization requirement.
   - If coverage inactive or missing, collect guarantor details and fallback payment options.

3. Order and perform laboratory tests
   - Ensure orders include: ordering provider, order date/time, requested tests (internal codes), specimen type, priority, clinical indication.
   - Map internal test codes to CPT codes and unit-of-service rules during order capture.

4. Proper coding of laboratory services
   - Medical Coder reviews order and selects CPT/HCPCS codes and ICD-10 diagnosis codes.
   - Apply modifiers and unit-of-service rules (e.g., multiple specimens) as required by payer policies.
   - Validate code-diagnosis linkage using a rules engine; flag mismatches for review.

5. Documentation of test results
   - Results must include result value, units, reference ranges, flags (H/L), interpretation notes, result author, and finalized timestamp.
   - Attach report PDF when required by payer or local regulation.

6. Review results for medical necessity
   - Automated check: rules engine verifies whether ordered tests are supported by the diagnosis and patient history.
   - If additional clinical documentation is needed, route to ordering provider for supporting notes.

7. Preparation of billing information
   - Billing clerk compiles: patient demographics, payer mapping, CPT/ICD, modifiers, result attachments, prior auth numbers, and provider NPI.
   - Validate payer-specific requirements (e.g., place of service codes, claim-type) using payer rules.

8. Submit the claim
   - Send claims via EDI (837) to clearinghouse or directly to payer depending on contractual setup.
   - Track submission status and acceptance/acknowledgement (TA1/999).

9. Payment posting and tracking
   - Receive ERA/835 files; auto-post remittances when match confidence is high.
   - For manual payments, post via billing UI and attach remittance documents.
   - Reconcile bank deposits against posted payments daily.

10. Denial management and appeals
   - Categorize denials (eligibility, coding, missing documentation, bundling) and route to AR specialist.
   - For correctable errors: correct claim and resubmit within payer timelines.
   - For disputed denials: prepare appeal with supporting documents and track appeal lifecycle.

Data & field mappings (minimum set)

- Patient: patient_id, external_patient_id, name, dob, gender, address, phone, email
- Payer: payer_code, payer_name, payer_bin, payer_pcn, payer_type
- Coverage: policy_number, group_number, subscriber_name, effective_date, termination_date
- Order: order_id, provider_npi, order_datetime, test_codes (internal), sample_id
- Result: result_id, order_id, test_code, value, unit, reference_min, reference_max, flag, finalized_at
- Claim: claim_id, patient_id, payer_code, total_charge, billed_codes, modifiers, prior_auth

Integrations & protocols

- Eligibility: REST API (real-time) or batch eligibility lists; capture response and store raw payload for audit.
- Claims: EDI 837 (professional/Institutional as needed) via clearinghouse or direct submit.
- Remit: ERA/835 processing and auto-posting. Fallback to manual posting UI for exceptions.
- EHR/LIMS: HL7 v2 segments or FHIR resources to sync orders and results.

Error handling and retries

- Transient integration failures: retry with exponential backoff; alert if failure persists beyond thresholds.
- Data validation errors: surface to billing queue with clear reason and SLA for resolution.
- Reconciliation discrepancies: create exception tickets with workflow and escalation.

KPIs and reporting

- Denial rate (by reason)
- Days in AR (average days outstanding)
- First-pass acceptance rate
- Time-to-payment (submission-to-payment)
- Appeals success rate

Audit & compliance notes

- Retain claim and remittance records for regulatory retention period (configurable per region).
- All changes to claim data must be auditable with who/when/reason fields.
- PHI access logged; role-based access enforced.

Acceptance criteria & testing

- End-to-end test case: register patient, create order, capture result, code claim, submit EDI 837, receive 835 and auto-post — payment posts to patient account and bank reconciliation matches.
- Denial test case: simulate coding mismatch leading to denial; ensure denial is classified, routed, corrected and resubmitted; track appeal success.

Appendix: sample flows, error codes and common payer rules

(Include payer-specific mappings, common denial codes and example EDI segment snippets in this appendix as needed.)
