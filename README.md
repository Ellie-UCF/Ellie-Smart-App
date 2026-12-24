# ELLIE Smart App

**Engage. Learn. Labs. Identify. Empower.**

**ELLIE** helps patients review their health information before an appointment. It brings recent results, medications, conditions, immunizations, and allergies into one summary. Patients can explore type 2 diabetes and cardiovascular risk and share their summary using a QR code. 

## LAUNCH INSTRUCTIONS

[Open ELLIE Smart App](https://ellie-ucf.github.io/Ellie-Smart-App/) · [Direct demo launch](https://ellie-ucf.github.io/Ellie-Smart-App/launch.html?demo=regina) · [Source repository](https://github.com/Ellie-UCF/Ellie-Smart-App)

ELLIE uses patient standalone launch in the SMART Health IT R4 sandbox. The launch settings are built into the app, so there are no settings to enter.

Select **Sign in** to view an existing patient in the sandbox.

1. Click **Open ELLIE Smart App** above.
2. Select **LAUNCH ELLIE DEMO** and select **Approve** if prompted by the SMART Health IT R4 sandbox.
3. Confirm **Regina Falange** appears in the patient header. Complete the remaining Diabetes Screening Dial questions and select **Show screening score**. The cardiac dial displays Regina’s estimated 10-year ASCVD risk.
4. Under **What to share**, choose Recent Vital Signs, Laboratory Results, Medications, Problems, or Immunizations, and set **Share for** to 24 hours, 72 hours, 1 week, or 2 weeks. Select **Create health link**, then open the link or scan the QR code to see the shared summary.

Each time LAUNCH ELLIE DEMO starts, ELLIE checks for Regina Falange’s synthetic patient chart. If the sandbox has deleted it, ELLIE restores the full demo chart before signing in.

## REQUIREMENT 1: Working app and clear purpose

**ELLIE** helps patients prepare for an appointment by bringing recent results, medications, conditions, immunizations, and allergies into one view.

The course starter code provided patient sign-in, a basic summary, and the SMART Health Link flow. ELLIE adds a reorganized dashboard, dated results and clinical lists, height and weight in US units, rounded measurements for readability, two risk dials, and a one-click synthetic demo that restores the missing sample record.

## REQUIREMENT 2: FHIR Data retrieval and use

ELLIE is a static GitHub Pages app. SMART App Launch supplies the patient context and authorizes reads from the SMART Health IT FHIR R4 sandbox. ELLIE reads Patient, Observation, Condition, MedicationRequest, Immunization, and AllergyIntolerance resources.

Clinical resources reference the Patient through a `subject` or `patient` field. ELLIE uses the patient ID from the SMART session to retrieve that patient’s records. Paths below are relative to the active FHIR base URL.

| FHIR resource | Example request | Where it appears |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | Name, sex, birth date, calculated age, and location when recorded |
| Observation | `GET Observation?patient={id}&_count=20` | Laboratory Results and recent vital signs |
| Condition | `GET Condition?patient={id}&_count=20` | Problems and onset dates when available |
| MedicationRequest | `GET MedicationRequest?patient={id}&_count=20` | Medications, dosing instructions, and a start or order date |
| Immunization | `GET Immunization?patient={id}&_count=20` | Vaccine names and administration dates |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}&_count=20` | Allergy names and recorded onset dates |

## REQUIREMENT 3: SMART workflow and settings

| Setting | Value |
| --- | --- |
| Launch type | Patient standalone |
| FHIR issuer (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/{encoded-launch-options}/fhir`. ELLIE builds this URL in `launch.html`. The demo options select Regina. |
| Client ID | `my_web_app`, a public sandbox client |
| Redirect URL | `https://ellie-ucf.github.io/Ellie-Smart-App/index.html` |
| SMART library | `fhirclient@3.0.1` |
| Requested scopes | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read` |

The SMART library uses the issuer URL to discover the sandbox’s authorization and token endpoints. The server can grant fewer scopes than the app requests.

`launch/patient` requests patient context. `openid` requests OpenID Connect (OIDC) sign-in, and `fhirUser` requests information identifying the signed-in user as a FHIR resource. The `patient/*.read` scope pattern above is expressed as individual resource scopes and grants reads for the selected patient. `FHIR.oauth2.authorize()` starts browser sign-in and approval using the authorization code flow with PKCE. After approval, the sandbox redirects the browser to `index.html` with an authorization code. `FHIR.oauth2.ready()` uses the code and the PKCE verifier created for that sign-in attempt to request an access token from the sandbox. The resulting SMART client uses that access token for FHIR reads.

## REQUIREMENT 4: Accurate and understandable information

**Not recorded** means a value or date was unavailable in the retrieved data. **None recorded** means the section has no entries to display. Several summary lists also fall back to an empty display if their request fails. The broad resource queries fetch a limited page, so a blank or short list cannot confirm that the complete chart has no more entries. If the dedicated recent-results request fails, ELLIE displays a load message and shows **Unavailable** for results it could not recover. A failed sign-in or patient read is shown as an error.

- **Medication example.** Regina’s omeprazole entry comes from a `MedicationRequest`. ELLIE shows the medication name and the prescribed instructions from that request. The chart entry does not establish whether Regina is taking the medication.

- **Diabetes screening.** The point-based questionnaire follows the CDC prediabetes risk test. Age is calculated from date of birth and BMI is taken from the chart when available. Those fields are read-only when filled from the chart. The display is a screening score. [CDC risk test and scoring](https://www.cdc.gov/diabetes/widgets/risktest/)
- **Heart and stroke risk.** Regina’s synthetic chart provides the inputs for the base AHA PREVENT 10-year ASCVD equation. Other sandbox records can display available inputs. [AHA PREVENT calculator](https://professional.heart.org/en/guidelines-and-statements/prevent-calculator)
  
## REQUIREMENT 5: Responsible development

- **Synthetic data.** Regina Falange is a fictional patient (ever watch *Friends*?). ELLIE uses the SMART Health IT R4 sandbox. If a sandbox reset removes Regina’s chart, the demo restores it before signing in.
- **Patient access.** The signed-in SMART session requests read access to the selected patient’s chart. The demo’s setup step is separate and writes only the bundled synthetic records needed to restore Regina’s chart.
- **Account and sharing privacy.** ELLIE uses a public client ID. The SMART library keeps the access token in browser session storage, and signing out clears that storage. The repository and recording should contain no passwords or access tokens. Create health link uploads the encrypted summary. The link and QR code carry the key needed to open it, so share them only with the intended recipient and use synthetic data for this demo.
- **Limits.** Sandbox charts can be incomplete. An empty section does not confirm that the patient has no records of that type. The diabetes dial is a screening tool, and the cardiac estimate is enabled for Regina’s demo. ELLIE is an educational demonstration.

## REQUIREMENT 6: Kill the Clipboard

**Create health link** puts the patient's medications, allergies, and other chart information into an International Patient Summary (IPS) and shares it through a SMART Health Link and QR code. A compatible viewer can open the summary, reducing the need to re-enter the same information.

- **Sharing workflow.** ELLIE retrieves the sandbox FHIR resources, assembles an International Patient Summary (IPS) document Bundle in the browser, encrypts it, uploads the encrypted document to the SHL demo service, and creates a SMART Health Link and QR code. A compatible viewer uses the link to retrieve and decrypt the document. Share synthetic data only. [IPS](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)

This is an educational sandbox demonstration. The screening results are intended for the demo and are unsuitable for clinical decision-making.

Patients can choose which sections to share. Recent Vital Signs includes the latest height, weight, blood pressure, and BMI when available. Laboratory Results includes labs such as HDL and LDL. Patient identity is always included. Allergy records are withheld from these demo shares. Required IPS section headings remain when withheld, but the underlying records are excluded. The demo host stops serving the manifest to new requests after the selected duration. Expiration does not retract copies a recipient already saved.

**DATA FLOW**

![ELLIE flow diagram](./ELLIE%20FLOW%20DIAGRAM.png)

## REPOSITORY AND PUBLISHING

| File | Purpose |
| --- | --- |
| `index.html` | Public home page, SMART redirect target, dashboard, risk displays, and SMART Health Link creation |
| `launch.html` | Standalone SMART sign-in and synthetic demo record restoration |
| `health.html` | Static hosting check |
| `.nojekyll` | Serves the static files directly |

Publish from a branch in **Settings → Pages → Build and deployment**. Select **main** and **/(root)** for the project site. [GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

ELLIE is based on the [Break the Code SMART Patient App starter](https://github.com/samoanGuy7/Smart-App).
