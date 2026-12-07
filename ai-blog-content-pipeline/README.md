# AI Blog Content Pipeline

## What it does

Reads pending blog topics and prompt templates from Google Sheets, has an AI agent write the post in several languages, generates a banner image with Gemini, and sends everything to a second AI agent for review. Approved posts are published through the site API, rejected ones are saved as unpublished, and the result is written back to the sheet.

## The problem it solves

Writing SEO blog posts for a health and medicine site in several languages took a lot of manual work: writing, translating, making a banner, checking the content, and uploading it. This workflow turns one row in a sheet into a reviewed, multilingual post with an image, and keeps a human-readable status for every topic.

## How it works

![Workflow screenshot](screenshot.png)

1. **Schedule Trigger** runs every 10 minutes.
2. **Topic_list** reads rows from the topics tab where `Status` is `Pending`.
3. **Prompt_list** reads the prompt templates tab (system role, user prompt template, image rule).
4. **Merge** joins each topic with its prompt template using the `Blog Type` column.
5. **Prompt structure in multi lingual** (Code) fills the template placeholders (topic, medicine name, keywords, FAQs, product URLs), removes duplicate rows, and creates one item per target language from the `Languages` column.
6. **ContentWriter** (AI Agent, GPT-4.1) writes the post for each language and returns JSON with the title and HTML content.
7. **content restructure for API call** (Code) cleans and parses the AI output, groups all languages of the same topic together, builds a slug and meta description, and splits the HTML into heading and content sections in the shape the site API expects.
8. **Generate Image** (Gemini 2.5 Flash Image) creates a 16:9 banner. The prompt changes the color theme based on the topic, so images do not all look the same.
9. **Edit Image** resizes the banner to 1479 x 832.
10. **Image Upload to Storage** uploads the image and returns its public URL.
11. **Review Agent** (AI Agent, GPT-4.1 mini) acts as an editor. It checks the English and Hindi posts for medical safety, tone, HTML structure and translation quality, and is instructed to check the banner against image rules (correct product shape, no brand names or text, realistic look). It must return JSON with `status`, `rejection_reason`, `text_score` and `image_score`.
12. **Review_structure** (Code) parses the review JSON. If parsing fails, the item is marked with an error instead of crashing the run.
13. **Review Passed?** checks if `status` is `APPROVED`.
14. **Post Publish** sends the post with `isPublidhed: true`. **Post Unpublish** sends it as a draft with `isPublidhed: false`.
15. **Add Published Data in Sheet** / **Add UnPublished Data in Sheet** update the original row with `Completed` or `Unpublished` and the post URL.

## Tools used

- n8n (Schedule, Google Sheets, Merge, Code, AI Agent, IF, HTTP Request, Edit Image)
- OpenAI GPT-4.1 (writer) and GPT-4.1 mini (reviewer)
- Google Gemini 2.5 Flash Image (banner generation)
- Google Sheets (topic queue, prompt templates, status tracking)
- A REST API for the blog CMS and file storage

## Key design decisions

- **Sheets as the control panel.** Topics, prompts and image rules live in Google Sheets, so the content team can change prompts or add topics without opening n8n.
- **One prompt template per blog type.** Templates use placeholders like `{{Topic}}` and `{{Medicine Name}}`, so the same workflow handles comparison posts, FAQ posts and others.
- **Handling AI output format.** LLMs often wrap JSON in markdown fences or add extra text. The Code nodes strip the fences and parse the JSON inside a `try/catch`. If the review output cannot be parsed, it does not pass the `APPROVED` check, so a broken response never gets published.
- **Retry on external calls.** Image generation, image upload and the publish calls depend on outside services that sometimes time out. These nodes have retry on fail turned on (3 tries, 5 seconds apart), so a short outage does not fail the whole run.
- **Separate writer and reviewer.** The agent that writes the content does not approve it. A second agent with its own instructions and a cheaper model reviews it, which works like a quality gate.
- **Safe failure path.** Rejected content is not thrown away. It is still saved as unpublished, so an editor can fix it by hand instead of generating it again.
- **Status written back to the sheet.** Each topic row moves from `Pending` to `Completed` or `Unpublished`, so the sheet always shows what happened, and the next run only picks up pending rows.

## How to run it

1. In n8n, go to **Workflows > Import from File** and select `workflow.json`.
2. Create these credentials and select them on the nodes that show a warning:
   - OpenAI API (OpenAI Chat Model, OpenAI Chat Model2)
   - Google Gemini API (Generate Image)
   - Google Sheets OAuth2 (all four sheet nodes)
3. Replace the placeholders:
   - `YOUR_SHEET_ID` and `YOUR_TAB_ID` in the four Google Sheets nodes (or pick your sheet from the list)
   - `YOUR_STORAGE_URL` and `YOUR_API_KEY` in **Image Upload to Storage**
   - `YOUR_SITE_URL` and `YOUR_API_KEY` in **Post Publish** and **Post Unpublish**
   - `YOUR_SITE_URL` in the two "Add ... Data in Sheet" nodes and in **content restructure for API call**
   - `YOUR_EMAIL` in **Post Publish**, **Post Unpublish** and **content restructure for API call**
4. Prepare the sheet:
   - Topics tab: `Status`, `Blog Type`, `Topic`, `Medicine Name`, `Active Ingredient`, `Primary Keyword`, `Secondary Keywords`, `Comparison Medicine`, `Languages`, `FAQs`, `Product URL`, `Comparison Product URL`, `Image URL`, `Published_url`
   - Prompts tab: `Blog Type`, `System Role`, `User Prompt Template`, `Image_rule`
5. Add a row with `Status` set to `Pending` and run the workflow once manually to test.

The request body in the publish nodes matches the CMS this was built for. If your CMS has a different API, change the body in **Post Publish** and **Post Unpublish**.
