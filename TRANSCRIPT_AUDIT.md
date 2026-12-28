# Transcript Audit — ScrubRoom

The [existing AOSSIE draft PR](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps/pull/1) documents the submitted 39-file `prompts/` sequence. It contains authentic user-facing prompts and responses with local usernames redacted. The explainer uses a separate synthetic fixture.

## Reviewing future exports

1. Export only user-facing prompts and assistant responses from the conversation UI.
2. Import them into ScrubRoom, review every finding, and manually redact any private information that the tools missed.
3. Export the ZIP and extract `prompts/NNNN-(prompt|response).md` into the project folder.
4. Review the extracted files for ordering, completeness, and privacy before submitting them.
