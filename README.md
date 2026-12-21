# ELLIE Smart App

**Engage. Learn. Labs. Identify. Empower.**

ELLIE helps patients review their health measurements and prepare for a conversation about type 2 diabetes and cardiovascular risk. It brings recent results, medications, problems, immunizations, and allergies into one patient summary. Built for the Fall 2026 HL7 Break the Code cohort.

## Try the demo

1. Open the [ELLIE Smart App](https://ellie-ucf.github.io/Ellie-Smart-App/).
2. Select **LAUNCH ELLIE DEMO** and approve the SMART sandbox request if prompted.
3. Review the fictional patient Regina Falange’s chart. Complete the remaining Diabetes Screening Dial questions and select **Show screening score**. The cardiac dial displays Regina’s estimated 10-year ASCVD risk.
4. Select **Create health link**, then open or scan the QR code in a compatible viewer to see the shared summary.

The demo launch restores any missing Regina records before signing in. Use **Sign in** for the sandbox’s regular patient picker.

## How it works

ELLIE is a static GitHub Pages app. SMART App Launch supplies the patient context and authorizes reads from the SMART Health IT FHIR R4 sandbox. ELLIE reads Patient, Observation, Condition, MedicationRequest, Immunization, and AllergyIntolerance resources.

- **Diabetes screening.** The point-based questionnaire follows the CDC prediabetes risk test. Age is calculated from date of birth and BMI is taken from the chart when available. Those fields are read-only when filled from the chart. The display is a screening score. [CDC risk test and scoring](https://www.cdc.gov/diabetes/widgets/risktest/)
- **Heart and stroke risk.** Regina’s synthetic chart provides the inputs for the base AHA PREVENT 10-year ASCVD equation. Other sandbox records can display available inputs. [AHA PREVENT calculator](https://professional.heart.org/en/guidelines-and-statements/prevent-calculator)
- **Sharing.** ELLIE retrieves the sandbox FHIR resources, assembles an International Patient Summary (IPS) document Bundle in the browser, encrypts it, uploads the encrypted document to the SHL demo service, and creates a SMART Health Link and QR code. A compatible viewer uses the link to retrieve and decrypt the document. Share synthetic data only. [IPS](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)

This is an educational sandbox demonstration. The screening results are intended for the demo and are unsuitable for clinical decision-making.

## Repository and publishing

| File | Purpose |
| --- | --- |
| `index.html` | Public home page, SMART redirect target, dashboard, risk displays, and SMART Health Link creation |
| `launch.html` | Standalone SMART sign-in and synthetic demo record restoration |
| `health.html` | Static hosting check |
| `.nojekyll` | Serves the static files directly |

Publish from a branch in **Settings → Pages → Build and deployment**. Select **main** and **/(root)** for the project site. [GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

ELLIE is based on the [Break the Code SMART Patient App starter](https://github.com/samoanGuy7/Smart-App).
