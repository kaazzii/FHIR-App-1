# FHIR App 1 — Nursing Intake Prototype

A static, browser based FHIR R4 intake dashboard for rapid nursing review of outside records.

## Intake workflow

- Scan a SMART Health Link QR code, paste a SMART Health Link, or paste FHIR JSON.
- Resolve encrypted SMART Health Link manifest files in the browser and build a focused triage snapshot from FHIR resources.
- Bring active AllergyIntolerance entries forward, marking high criticality allergies in red. Flag selected high risk conditions such as anticoagulation, diabetes, and falls.
- Reconcile active MedicationRequest entries with a bedside checklist: taking as prescribed, not taking, or dose changed.
- Draft, edit, and copy an SBAR handoff for nurse review.
- Load sample data by selecting **Build snapshot** with the input blank.

## Publish with GitHub Pages

In **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then select **main** and **/(root)**. Open the repository's Pages URL after deployment.

The scanner uses the browser camera and requires camera permission on a secure origin. SMART Health Link manifest/file hosting must allow browser cross-origin requests (CORS). The page uses browser loaded libraries for QR scanning and JWE decryption.

This is an educational prototype, not a clinical decision support system. Verify imported data with the patient and care team before relying on it. No information is saved by this page; imported records are processed in the browser.
