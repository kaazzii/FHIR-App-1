# SMART Patient App — Nursing Intake Prototype

A static patient-facing SMART on FHIR app for GitHub Pages, with a nursing triage snapshot workflow.

## Bring in a patient

Use either option on the intake page:

- Paste a SMART Health Link or FHIR JSON, or scan a SMART Health Link QR code.
- Choose **Choose a patient from the original SMART sandbox** to open the existing SMART Health IT R4 standalone launch. The sandbox presents its patient selection flow; after sign-in, the app loads that patient's record into the same triage snapshot.

The snapshot highlights allergies and selected risk conditions, lists active MedicationRequest resources for bedside reconciliation, and drafts an editable, copyable SBAR note. Blank input loads sample data.

## Publish with GitHub Pages

In **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then select **test** and **/(root)** to publish this branch.

The camera requires permission on a secure origin. SMART Health Link manifest and file hosting must allow browser CORS requests. Browser loaded libraries support QR scanning, JWE decryption, and SMART App Launch.

This is an educational prototype, not a clinical decision support system. Verify imported data with the patient and care team before relying on it. Imported records are processed in the browser.
