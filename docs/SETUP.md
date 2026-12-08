# Setup notes

Follow the main [README](../README.md) for the complete installation and run
instructions.

Before using the workflows, verify:
- Both n8n workflow exports are present in `workflows/`.
- The `brand_profiles` and `campaigns` Data Tables exist with matching columns.
- All required n8n credentials are configured.
- Brand IDs are generated dynamically Brand ID matches a row in `brand_profiles`.
- Buffer channel IDs point to connected accounts.
- Production Form Trigger URLs are used for customer submissions.
- The workflow timezone remains `Asia/Karachi` unless intentionally changed.
