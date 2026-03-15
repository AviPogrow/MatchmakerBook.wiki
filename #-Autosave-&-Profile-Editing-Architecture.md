
MatchmakerBook includes a profile editing workflow designed to minimize data loss while matchmakers are entering or reviewing candidate information.

Because profile forms can contain many fields and may take time to complete, the system uses an autosave mechanism to preserve user edits without requiring manual saves.

---

## Editing Workflow

```text
User Edits Profile Form
        ↓
Form Field Change Detected
        ↓
Autosave Trigger (Debounced)
        ↓
Draft Profile State Saved
        ↓
User Continues Editing
        ↓
Final Profile Saved to Firebase
```

---

## Profile Editing Interface

Candidate profiles are created and edited using a dynamic form interface built with the Eureka forms library.

The form allows matchmakers to:

- review parsed resume data
- edit incorrect fields
- add additional profile details
- verify references
- finalize candidate profiles

Because profiles may contain many attributes, autosave helps ensure that partial progress is not lost.

---

## Autosave Strategy

Autosave is triggered when the user modifies form fields.

However, saving immediately after every change would create excessive database writes.

To avoid this, the app uses a **debounced autosave strategy**:

1. A form field change is detected
2. A short delay is introduced
3. If no additional edits occur, the profile draft is saved

This ensures efficient saving while maintaining a responsive editing experience.

---

## Preventing Programmatic Save Loops

Some profile fields are populated automatically when importing data from:

- OCR resume parsing
- Share Extension imports
- Contacts imports

These programmatic updates should **not trigger autosave**, otherwise the system would save incomplete or intermediate states.

To prevent this, autosave is only triggered when the change originates from **user interaction** rather than internal data population.

---

## Draft Preservation

If the app is closed or interrupted while a matchmaker is editing a profile, the saved draft allows the editing session to be restored.

This protects against data loss during long editing sessions.

---

## Why This Architecture Matters

Candidate profiles often require significant manual review and editing.

Autosave allows matchmakers to focus on verifying candidate information rather than worrying about losing work.

This improves the reliability of the editing workflow and supports real-world usage where profile creation may take several minutes.