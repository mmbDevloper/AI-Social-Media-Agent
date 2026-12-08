# AI Social Media Agent

An AI-powered social media automation project built with **n8n**. It creates brand-aware social content and campaign images, validates the content, requests human approval, and schedules approved posts through Buffer.

> **Project status:** Functional prototype tested with Hamidi Bakers. Production hardening is still required.

## Main workflow

1. Collect a campaign idea and selected platforms.
2. Load the saved brand profile.
3. Generate platform-specific captions with AI.
4. Use a fallback model if the primary generation step fails.
5. Validate content and apply X character-limit correction when needed.
6. Generate a campaign image and save it to Google Drive.
7. Send the campaign for human approval.
8. If approved, collect a publishing date and time.
9. Validate the schedule using `Asia/Karachi`.
10. Upload the image to Buffer and create platform-specific scheduled posts.

## Workflows

| Workflow | Purpose |
|---|---|
| `00 - Brand Voice Setup` | Collects brand details, existing images/captions and logo; creates and stores a visual brand profile. |
| `01 - AI Social Media Agent - Input Intake` | Accepts campaign ideas, generates and validates content, handles approval, collects a schedule and publishes through Buffer. |

## Technology

- **n8n** — workflow automation
- **Google Gemini** — brand analysis and content generation
- **Groq** — fallback generation and X content correction
- **Cloudflare FLUX Schnell** — campaign image generation
- **Google Drive** — brand and campaign asset storage
- **n8n Data Tables** — brand profiles and campaign records
- **Buffer API** — social scheduling and publishing

## Requirements

Before importing and running the workflows, prepare:

- An n8n instance (the project was developed on self-hosted n8n 2.43.7).
- Google Drive OAuth credentials.
- Gemini API access.
- Groq API access.
- Cloudflare FLUX API access.
- A Buffer account and API key.
- An email credential for approval notifications.
- Connected Buffer channels for the platforms you intend to publish to.

Node names, API fields and credential options can vary between n8n versions. Review imported nodes and reselect credentials after importing.

## Installation and setup

### 1. Get the project

Clone this repository or download the ZIP and extract it.

```bash
git clone https://github.com/mmbDevloper/AI-Social-Media-Agent
cd AI-Social-Media-Agent
```

### 2. Import the workflows

In n8n:

1. Open **Workflows**.
2. Choose **Import from File**.
3. Import `workflows/00-brand-voice-setup.json`.
4. Import `workflows/01-ai-social-media-agent.json`.
5. Open each workflow and configure its credentials and node settings.
6. Save the workflows.

**Important:** The workflow JSON exports are not included in this starter package because the actual exports were not provided when this repository package was generated. Export your two working workflows from n8n and place them in the `workflows/` folder using the filenames above. Do not replace them with guessed or recreated workflow files.

### 3. Create the n8n Data Tables

Create these two Data Tables in n8n before running the workflows. Use the exact table and column names expected by the workflow nodes.

#### Table: `brand_profiles`

| Column | Purpose |
|---|---|
| `brand_id` | Brand identifier |
| `brand_name` | Brand name |
| `brand_url` | Website or social URL |
| `industry` | Business industry |
| `target_audience` | Intended audience |
| `products_services` | Products or services |
| `preferred_language` | Content language |
| `post_captions` | Existing brand captions |
| `visual_profile` | Generated brand guidelines |
| `logo_file_id` | Google Drive logo file ID |

#### Table: `campaigns`

| Column | Purpose |
|---|---|
| `campaign_id` | Campaign identifier |
| `brand_name` | Brand name |
| `idea` | Campaign idea |
| `approval_status` | Pending, Approved or Rejected |
| `image_file_id` | Google Drive campaign image ID |
| `submitted_at` | Campaign submission timestamp |
| `responded_at` | Approval response timestamp |

Use text columns unless your workflow explicitly expects another type. The workflow's Data Table nodes must point to these exact tables and columns.

**Current implementation note:** Workflow 01 uses the temporary brand ID `hamidi-bakers` when retrieving the brand profile. Ensure the `brand_profiles` table contains a matching row, or update the workflow to use your own brand ID.

### 4. Configure credentials and services

Set up credentials in n8n for:

- Google Drive
- Gemini
- Groq
- Cloudflare
- Buffer API
- Email

Do not paste API keys into workflow Code nodes or commit them to GitHub. Store secrets in n8n credentials or your hosting platform's secret/environment-variable manager.

For Buffer, connect the social accounts, create an API key, and verify the organization and channel IDs. The tested setup used Instagram Professional and X channels.

### 5. Configure Google Drive

Ensure the Google Drive credential can create and read the folders/files used by the workflows. The brand logo and generated campaign images are stored in Drive; the workflow uses their file IDs later.

### 6. Publish the forms

1. Publish each workflow that uses a Form Trigger.
2. Copy its **Production URL** from the Form Trigger node.
3. Share the Production URL with the person submitting the form.
4. The customer opens the link and submits the form; they do not need access to the n8n editor.

Clicking **Execute Workflow** in the n8n editor uses the Test URL. It does not switch the form to Production. Production submissions are initiated by opening and submitting the Production URL.

### 7. Run the project

#### First: configure a brand

1. Open the Production URL for `00 - Brand Voice Setup`.
2. Enter the brand name, URL, industry, audience, products/services and preferred language.
3. Add existing captions, reference images and the logo where available.
4. Submit the form.
5. Confirm that the brand profile is created in `brand_profiles` and assets are stored in Google Drive.

#### Then: create and publish a campaign

1. Open the Production URL for `01 - AI Social Media Agent - Input Intake`.
2. Enter a campaign idea and optional reference URL.
3. Select the target platforms.
4. Submit the form.
5. Review the generated captions and campaign image in the approval notification.
6. Approve or reject the campaign.
7. If approved, enter a future publishing date and time.
8. Submit the schedule form.
9. Check the Buffer queue and confirm that the posts are scheduled for the intended channels and time.

The schedule uses **`Asia/Karachi` (UTC+05:00)**. The workflow converts the selected local time to UTC for Buffer. Always choose a future time; a time that has already passed can result in immediate publishing.

## Testing examples

The workflow was tested with these Hamidi Bakers campaign ideas:

| # | Example campaign idea | Platforms selected |
|---|---|---|
| 1 | Assorted cookie gift boxes | LinkedIn, X |
| 2 | Chocolate birthday cakes | LinkedIn, Instagram, X |
| 3 | Signature brownies for an evening treat | LinkedIn, Instagram, X |
| 4 | Assorted cookies with tea | LinkedIn, Instagram, X |
| 5 | Brookies — brownie and cookie combination | LinkedIn, Instagram, X |
| 6 | Chocolate chip cookies for sharing | LinkedIn, Instagram, X |
| 7 | Brownies and cookies for family gatherings | LinkedIn, Instagram, X |
| 8 | Fresh cookies as a thoughtful gift | LinkedIn, Instagram |
| 9 | Chocolate brownies for a relaxing evening | LinkedIn, Instagram, X |
| 10 | Cakes and brownies for special moments | LinkedIn, Instagram, X |

**Validation result:** 10 out of 10 campaign ideas passed the implemented validation rules. This is a validator pass rate, not a guarantee of factual accuracy or creative quality.

### Example generated campaign

**Input idea:** `Best Brownies in Karachi, Let's Share Happiness Together`

**Instagram caption excerpt:**

> Karachi, let’s make the day a little sweeter. 🍪✨
>
> There’s something about sharing a batch of brownies that just brings people together. Whether you’re catching up with friends or just need a treat, our brownies are baked to be shared.
>
> Drop by Hamidi Bakers and grab a box for your favorite people.

**X caption excerpt:**

> Looking for the best brownies in Karachi? Stop by Hamidi Bakers and pick up a box to share with your friends. Happiness is definitely better when shared.

### Integration tests completed

- Gemini content generation and Groq fallback.
- X character-limit correction.
- Content and hashtag validation.
- Cloudflare image generation.
- Google Drive asset storage.
- Human approval response.
- Schedule form and Pakistan-to-UTC conversion.
- Buffer image upload.
- Instagram Professional account publishing.
- X publishing.

Instagram and X publishing were tested successfully. During testing, an earlier publishing time caused an X post to be submitted more than once. Duplicate-post protection is therefore a known outstanding improvement.

## Current platform support

| Platform | Current setup |
|---|---|
| Instagram | Connected and tested |
| X (Twitter) | Connected and tested |
| LinkedIn | Not connected in the tested Buffer account |
| Facebook | Not connected in the tested Buffer account |

Only selected platforms with available channel IDs and valid content should be processed.

## Known limitations and next improvements

- Add duplicate-post protection/idempotency before production use.
- Store Buffer post IDs and track final publishing status.
- Improve error handling and retry behavior for API and media failures.
- Add reliable logo compositing to generated images.
- Replace the temporary hardcoded brand ID with dynamic brand selection.
- Test all selected platforms and account types before enabling them for customers.

## Security

- Never commit API keys, OAuth tokens, passwords, n8n encryption keys or real `.env` files.
- Do not commit customer submissions, private campaign data, execution logs or credential exports.
- Review exported workflow JSON before committing it. Remove or replace any sensitive values.
- Keep secrets in n8n credentials or a secure secret manager.
- Restrict access to n8n and approval links.

See [SECURITY.md](SECURITY.md) and [.gitignore](.gitignore).

## Environment variables

The workflows use n8n-managed credentials, so this project does not require a `.env` file by default. `.env.example` is included as a placeholder for deployment-specific variables if you later choose to manage configuration through environment variables. Never put real secrets in `.env.example`.

## Repository contents

```text
ai-social-media-agent/
├── workflows/
│   └── README.md
├── docs/
│   └── SETUP.md
├── screenshots/
│   └── README.md
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
└── SECURITY.md
```

## License

See [LICENSE](LICENSE). Choose and review a license before distributing or reusing this project.
