# Research Lead Enrichment with n8n

A research equipment supplier receives paper alerts in Gmail. Which research teams are relevant, and who should review an introduction? This 19-node workflow uses a paper’s metadata to select one author, score the fit, and prepare a Gmail draft for a person to review.

[Download the workflow](research-lead-enrichment.json) · [Try a sample alert](sample-alert.md)

## How it works

1. Every 15 minutes, look for unread messages labeled `research-alerts`. Mark matching threads read and extract paper identifiers or titles.
2. Retrieve work and author metadata from OpenAlex. Deduplicate by work ID, with a 90-day history in production.
3. Use Europe PMC and affiliation text to find published email addresses. Rank authors and select one per paper. If the selected author has no email, the workflow skips the paper.
4. Score scientific relevance (30), product fit (25), scale-up potential (20), funding signals (15), and decision-making role (10). The workflow recalculates the total in code.
5. Create a Gmail draft when the score reaches the configured threshold (40 by default) and the email body is populated. The reviewer sees the score breakdown and rationale below the signature.

## Setup

- Create a new workflow in n8n. Open the workflow menu and choose **Import from File**, then select `research-lead-enrichment.json`.
- Connect your Gmail OAuth credential in **Get Alert Emails**, **Mark Thread Read**, and **Create Gmail Draft**. Create the Gmail label `research-alerts`.
- In **Nemotron 3 Ultra (Primary)**, select an OpenAI-compatible credential configured for NVIDIA with base URL `https://integrate.api.nvidia.com/v1` and your NVIDIA key. In **Groq (Fallback)**, select your Groq credential and confirm your account has access to the configured model. If needed, select an available chat model in that node.
- In **Config**, replace the demo company, products, target customer, keywords, sender signature, and `openalex_mailto`. Set the minimum draft score for your use case.
- Run the sample manually. Inspect the execution and any resulting draft before publishing the schedule. Remove the internal notes before sending a reviewed email.

## Example and limits

In a demo run, OpenAlex resolved the single-use bioreactor paper with DOI `10.1002/bit.28529`. The selected author’s email was empty, so the workflow followed **Skip - No Email**. This illustrates a valid outcome when testing the workflow.

An address in another author’s affiliation does not guarantee that the selected author has one. A populated address is an extraction result, not a deliverability check. A fit score estimates relevance to the configured supplier; it does not establish purchase intent.

For repeat manual tests, mark the alert unread again. Scheduled runs also remember previously processed works. Use a fresh DOI when testing a published workflow.
