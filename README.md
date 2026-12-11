# n8n Lead Qualification (self-hosted)

A self-hosted n8n workflow that takes a website signup, enriches and scores it with an LLM, routes it to the right sales rep, logs it to Google Sheets, alerts that rep, and replies to the lead. Runs on your own machine with Docker.

![Workflow canvas](docs/workflow-canvas-v3.png)
*The workflow in the n8n editor. The red marks are credentials you connect after importing.*

## What it does

1. **Website lead form.** An n8n form collects name, email, company, job title, company size, what the lead wants to solve, phone (optional) and source.
2. **Log raw lead.** Writes the submission to the `Raw` tab of a Google Sheet. It matches on email, so a resubmission updates the row instead of duplicating it.
3. **AI enrich and score.** Gemini 2.5 Flash (via OpenRouter, JSON mode) infers the industry, a company size tier, a 0-100 buying intent and fit score, and a one-sentence reason.
4. **Route by company size.** A Switch sends 200+ companies to the Enterprise AE, 51-200 to the Mid-Market AE, and everything smaller to the SMB rep. Each rep node sets the rep's name and email, so changing a rep is a one-field edit.
5. **Log enriched lead.** Writes the lead, the AI fields and the assigned rep to the `Enriched` tab.
6. **Hot or nurture?** A score of 70 or more is Hot. Anything lower goes to Nurture.
7. **Rep alert.** The assigned rep gets the email. Hot leads say "follow up within the hour". Nurture leads say "logged, no action needed". Both include the AI's reasoning.
8. **Thank-you email to the lead**, naming the rep who will follow up, sent whichever branch ran.

A cheap, fast model is enough here, because this is a classification task. JSON mode removes the need for a separate parsing step.

### The prompt

System message:

```
You are a GTM lead-qualification assistant. Given lead details, infer likely industry and output ONLY valid JSON with keys: industry (string), company_size_tier (string), score (integer 0-100 for buying intent/fit), reasoning (one sentence). No markdown, no code fences, just raw JSON.
```

The user message passes every form field, one per line.

## Run it

**1. Start n8n**

```bash
docker compose up -d
```

Open http://localhost:8678 and create the owner account. Workflows and credentials are kept in the `n8n_data` Docker volume, so removing the container does not lose them.

Without Compose, the same thing as one command:

```bash
docker volume create n8n_data
docker run -d --name n8n -p 8678:5678 \
  -e N8N_EDITOR_BASE_URL="http://localhost:8678/" -e WEBHOOK_URL="http://localhost:8678/" \
  -e GENERIC_TIMEZONE="Asia/Dubai" -e TZ="Asia/Dubai" \
  -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true -e N8N_RUNNERS_ENABLED=true \
  -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

**2. Create the Google Sheet** with two tabs:

| Tab | Columns |
|---|---|
| `Raw` | First Name, Last Name, Email, Company, Job Title, Company Size, What are you looking for?, Phone Number, How did you hear about us? |
| `Enriched` | First Name, Last Name, Email, Phone Number, Job Title, Company, Company Size, Company Size Tier, Industry, What are you looking for?, Score, Reasoning, Assigned Rep, Rep Email |

**3. Import the workflow.** In n8n, go to Workflows > Import from file and pick `workflows/lead-enrichment-and-routing.json`.

**4. Connect credentials** in the nodes with red marks: Google Sheets OAuth2, Gmail OAuth2 and an OpenRouter API key. In both sheet nodes, pick your spreadsheet and tab, then refresh the column list. Put your team's names and emails in the three rep nodes (Enterprise AE, Mid-Market AE, SMB Rep). Keys live in n8n's credential store, never in the workflow file.

For Google OAuth, the redirect URI in Google Cloud must be exactly `http://localhost:8678/rest/oauth2-credential/callback`.

**5. Test it.** Open the form URL shown in the "Website lead form" node and submit the leads in `sample-data/test-leads.csv`. The file holds clear Hot leads, a borderline one and low-intent ones (a curious founder, a student), so both branches get exercised.

## Gotchas found while building it

- **Port 5678 blocked on Windows.** Docker failed with "An attempt was made to access a socket in a way forbidden by its access permissions", even though nothing used the port. `netsh interface ipv4 show excludedportrange protocol=tcp` showed 5678 inside a range Hyper-V had reserved. The fix is to map another host port (`8678:5678`).
- **OAuth callback on the wrong port.** n8n built its Google callback URL from port 5678. Setting `N8N_EDITOR_BASE_URL` and `WEBHOOK_URL` to the host port fixed it.
- **Score typed as text.** The Score comes back from Google Sheets as a string, which fails a strict number comparison. The Switch uses loose type validation for that reason.
- **Exports can leak data.** Exported workflow JSON can carry credential IDs, pinned test data and email addresses. `scripts/check_workflow.py` checks for these and for broken connections, and CI runs it on every push.

## Results

Tested end to end on a local install with Google Sheets, Gmail and OpenRouter connected. Leads from real companies with a clear need scored 85 to 95 and went down the Hot path, and low-intent leads went down the Nurture path. Both paths sent the thank-you email. Rep assignment was added afterwards and has been checked in the editor, not yet in a live run.

## Limitations

- Routing uses company size only. Territory, industry or round-robin within a segment would be extra Switch rules.
- The score has no written rubric. The model judges intent and fit, and the only hard rule is the 70 cut-off. A rubric in the prompt would make scores more consistent.
- The form is n8n's own. A real site would post to a Webhook node instead.

## Repository layout

```
docker-compose.yml                         n8n with a persistent volume, on port 8678
.env.example                               optional timezone override
workflows/lead-enrichment-and-routing.json the workflow (no credentials)
sample-data/test-leads.csv                 fake leads for testing both branches
scripts/check_workflow.py                  secret and connection checks for workflow exports
.github/workflows/check.yml                runs the check on every push
docs/workflow-canvas-v3.png                   editor screenshot
```
