# My Ortho Visit Portal

A patient-facing SMART on FHIR app that helps a patient get ready for an orthopedic appointment. The patient signs in, reviews their own record, and chooses which medications, allergies, conditions, and procedures to share with the orthopedic clinic through one SMART Health Link QR code.

**Live app:** https://xraygrl58.github.io/Smart-App/

Built by Jaclyne Therrien for the HL7 International Break the Code Fall 2026 FHIR App Builder Credential. It started from the course starter app, [samoanGuy7/Smart-App](https://github.com/samoanGuy7/Smart-App).

## The problem it addresses

At a new specialist visit, patients are often handed a clipboard or a tablet and asked to rebuild their history from memory: medications, allergies, conditions, and past surgeries. For an orthopedic visit, past procedures and current medications (such as blood thinners or NSAIDs) matter. This app pulls that information from the patient's existing record and lets the patient share it in one step, in the spirit of the CMS Kill the Clipboard initiative.

## What the user can do

1. Sign in as the patient through the SMART sandbox.
2. See their name, birth date, age, and gender in a patient banner at the top.
3. Review their conditions, allergies, medications, procedures and surgeries, immunizations, and results.
4. Under **Share with my orthopedic visit**, tick which of medications, allergies, conditions, and procedures to include.
5. Click **Create my ortho health link** to get a SMART Health Link and QR code the clinic can scan.

## How to launch it (step by step)

1. Open https://xraygrl58.github.io/Smart-App/ in a web browser.
2. Click **Sign in**. You are sent to the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/).
3. Pick any patient from the list. All patients in the sandbox are synthetic (fictional).
4. On the **Authorize App Launch** screen, click **Approve**. The list shows each permission the app asks for.
5. You return to the portal, which shows the patient's record.
6. In **Share with my orthopedic visit**, untick anything you do not want to share, then click **Create my ortho health link**.
7. Scan the QR code with a phone camera, or copy the link. It opens the summary in the public SMART Health Link viewer.

No account, password, or install is needed. The sandbox does not require a client secret.

**Health check:** https://xraygrl58.github.io/Smart-App/health.html shows a plain page that confirms the site is hosted.

## Settings

| Setting | Value | Where |
| --- | --- | --- |
| Launch type | Standalone patient launch (`launchOptions` value `3`) | `launch.html` |
| Issuer (`iss`) | SMART Health IT R4 sandbox, built as `https://launch.smarthealthit.org/v/r4/sim/<options>/fhir` | `launch.html` |
| `clientId` | `my_web_app` (public client, no secret) | `launch.html` |
| `redirectUri` | `index.html` (fhirclient turns it into the full GitHub Pages address) | `launch.html` |
| FHIR version | R4 | |

## FHIR resources used

| Resource | Shown as | Shared in the link? |
| --- | --- | --- |
| Patient | Patient banner (name, birth date, age, gender) | Yes, always (identifies whose summary it is) |
| Condition | Conditions | If ticked |
| AllergyIntolerance | Allergies | If ticked |
| MedicationRequest | Medications | If ticked |
| Procedure | Procedures and surgeries, with dates | If ticked |
| Immunization | Immunizations | No (shown only) |
| Observation | Results | No (shown only) |

Each resource is read with a search scoped to the signed-in patient, for example `GET [base]/Procedure?patient=<id>&_count=20`. The sandbox does not support `Patient/$summary`, so the app builds the summary in the browser.

The shared summary is an International Patient Summary style FHIR **Bundle** (type `document`). Its first entry is a **Composition** (LOINC 60591-5, "Patient summary Document") with one section per shareable topic:

| Section | LOINC code |
| --- | --- |
| Problems | 11450-4 |
| Allergies and intolerances | 48765-2 |
| Medications | 10160-0 |
| History of procedures | 47519-4 |

## SMART workflow

The app uses the [SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) standalone patient launch with the [fhirclient.js](https://docs.smarthealthit.org/client-js/) library.

**Scopes requested**

| Scope | Why it is needed |
| --- | --- |
| `launch/patient` | Asks the sandbox to let the user pick a patient during sign-in (patient context) |
| `openid fhirUser` | Identifies who signed in (OpenID Connect) |
| `patient/Patient.read` | Name, birth date, gender for the banner |
| `patient/Condition.read` | Conditions |
| `patient/AllergyIntolerance.read` | Allergies |
| `patient/MedicationRequest.read` | Medications |
| `patient/Procedure.read` | Procedures and surgeries (added for this portal) |
| `patient/Immunization.read` | Immunizations |
| `patient/Observation.read` | Results |

Every scope is read-only and limited to the patient in context. The granted scopes can be fewer than requested; if a search is refused, that section shows "Could not load this section from the record."

**Key functions**

- `FHIR.oauth2.authorize()` in `launch.html` sends the browser to the sandbox's authorization server with the client ID, scopes, redirect URI, and issuer. fhirclient handles discovery (`.well-known/smart-configuration`) and PKCE.
- `FHIR.oauth2.ready()` in `index.html` runs on the return page. It trades the authorization code for an access token and returns a FHIR client. On later visits it restores the session.
- `client.patient.read()` and `client.request()` then fetch the patient's resources with the access token.

```mermaid
sequenceDiagram
    actor Patient
    participant App as Portal (GitHub Pages)
    participant Auth as SMART sandbox auth server
    participant FHIR as SMART sandbox FHIR server
    participant SHL as SHL demo server (api.vaxx.link)
    Patient->>App: Open launch.html
    App->>Auth: authorize(): client ID, scopes, redirect URI, PKCE challenge
    Patient->>Auth: Pick patient, approve
    Auth->>App: Redirect to index.html with authorization code
    App->>Auth: ready(): trade code + PKCE verifier for access token
    App->>FHIR: GET Patient, Condition, AllergyIntolerance, MedicationRequest, Procedure, Immunization, Observation
    FHIR-->>App: FHIR resources (JSON)
    Patient->>App: Tick sections, click Create my ortho health link
    App->>App: Build Bundle, encrypt with random 256-bit key (JWE, A256GCM)
    App->>SHL: Create link, upload encrypted file
    App-->>Patient: shlink:/ link and QR code (key stays in the link)
```

## SMART Health Link

`createHealthLink()` in `index.html` encrypts the summary in the browser with a random 32-byte key, uploads only the encrypted file to the public [SHL demo API](https://api.vaxx.link), and builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) labeled "Orthopedic visit summary." The key is only in the link, so the hosting server cannot read the data. Anyone with the link or QR code can read what the patient chose to share, and the app says so on screen.

The public demo server is used for this course only. A real deployment would host the encrypted files on its own server.

## What I changed from the starter app

| Change | Why | How it affects the app |
| --- | --- | --- |
| Ortho-focused title, header, and card layout ("My Ortho Visit Portal") | Make the purpose clear to a patient preparing for an orthopedic visit | New look on `index.html`; new page title on `launch.html` |
| Patient banner with first and last name large and bold | The name was buried in one line with other details; the patient and front desk should see whose record it is at a glance | Birth date shown as "September 21, 1967"; age and gender underneath |
| Added Procedure resources and the `patient/Procedure.read` scope | Past surgeries and procedures matter for orthopedics | New "Procedures and surgeries" section with dates; new permission on the approval screen |
| **Share with my orthopedic visit** checkboxes | Let the patient decide what the clinic receives | The link includes only ticked sections; unticked sections are marked "Information Withheld" (`emptyReason` code `withheld`) so the clinic does not read them as "none" |
| Honest handling of missing data | A failed search used to show "None recorded," which looks like a clinical statement | Failed search: "Could not load this section from the record" (`emptyReason` `unavailable`). Empty result: "None found in this record" |

## Accurate and responsible data handling

- Uses only synthetic patients from the SMART Health IT sandbox.
- No secrets, passwords, or tokens are stored in this repository. The app is a public client and relies on PKCE.
- Missing or failed data is never shown as "no known allergies" or "none."
- The share screen warns that anyone with the link can read the shared summary.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows the record and creates the SMART Health Link. |
| `launch.html` | Standalone patient launch. Calls `FHIR.oauth2.authorize()`. |
| `launch/launch.html` | Optional patient picker that opens the full SMART patient browser. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Publishing your own copy

1. Fork this repository.
2. In **Settings, Pages**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
3. Open `https://<your-username>.github.io/<repo-name>/` and follow the launch steps above.

## Acknowledgments

Starter code and SMART Health Link approach from the HL7 Break the Code course (William Laolagi and Daniel Bach). Changes were planned and written with help from AI coding assistants (OpenAI Codex and Anthropic Claude) and reviewed and tested by me.
