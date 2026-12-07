# Freelance Lead Bidding

## What it does

Every 15 minutes, pulls new projects from the Freelancer.com API, drops the ones that clearly do not fit, and asks an LLM to score the rest. For good matches it drafts a proposal and either logs it (dry run) or submits the bid and posts a summary to Slack (live mode).

## The problem it solves

Good freelance projects get dozens of bids within the first hour, but checking every new post by hand takes a lot of time, and most posts are not a fit. This workflow does the first pass automatically: it filters, scores and drafts, so a person only has to look at the projects worth bidding on.

## How it works

![Workflow screenshot](screenshot.png)

1. **Every 15 minutes** (Schedule Trigger) starts the run.
2. **Config** (Set) holds every setting in one place: minimum budget, max existing bids, minimum description length, minimum AI score, focus and exclude keywords, job category IDs, `SANDBOX` and `DRY_RUN` switches, API token and bidder ID.
3. **Fetch active projects** (HTTP Request) calls the Freelancer API for fixed-price projects from the last hour in the selected job categories, with full description and employer info.
4. **One item per project** (Split Out) turns the response into one item per project.
5. **Normalize project** (Code) builds a clean record for each project: converts the budget to USD, reads employer reputation and verification flags, finds focus and exclude keyword matches, and pre-calculates pass/fail reasons. It also removes the API token from the data before it goes to any AI node.
6. **Hard filters** (Filter) keeps only projects that meet the minimum budget, have not too many bids, have a real description, contain no excluded keywords, and pass the employer trust check.
7. **AI: classify & score** (HTTP Request to Groq, `openai/gpt-oss-20b`) returns strict JSON: `quality_score` (0 to 10), `in_focus`, `is_generic`, `red_flags`, `reasoning` and `recommended_action`.
8. **Merge AI verdict** (Code) parses the AI JSON and makes the final decision in code: bid only if the AI says BID, the project is in focus, not generic, and the score is at least `MIN_QUALITY_SCORE`.
9. **Should bid?** (IF) sends good projects to the proposal step and the rest to **Log SKIPPED**.
10. **AI: draft proposal** (HTTP Request to Groq) writes a short proposal, a bid amount and delivery days, using only real portfolio projects.
11. **Prepare bid payload** (Code) parses the proposal, keeps the bid amount inside the client's budget, limits delivery to 1 to 60 days, and removes emails, links and phone numbers from the message.
12. **Attach bidder id** (Code) adds the bidder ID from Config.
13. **Live mode?** (IF) checks `DRY_RUN`.
    - Live: **Submit bid** posts the bid to the Freelancer API, then **Log SUBMITTED** records it and **Send a message** posts the project, score, bid and proposal to a Slack channel.
    - Dry run: **Log DRY_RUN** records what would have been submitted (`DRY_RUN_WOULD_BID`).

Every path ends in a log node (`SUBMITTED`, `DRY_RUN_WOULD_BID` or `SKIPPED`) with the project ID, title, score, reason and timestamp, so each run can be checked in the execution history.

## Tools used

- n8n (Schedule, Set, HTTP Request, Split Out, Code, Filter, IF, Slack)
- Freelancer.com API (projects and bids)
- Groq API with `openai/gpt-oss-20b` (classification and proposal writing)
- Slack (notification after a live bid)

## Key design decisions

- **Hard filters before AI.** Budget, bid count, description length, excluded keywords and employer trust are checked with plain rules first. Most projects are dropped here, so the AI is only called for projects that have a real chance. This keeps cost and rate-limit use low.
- **AI scores fit, rules handle money.** The classifier prompt tells the model to score only skill fit and clarity, and to ignore budget and competition, because those are already handled by the filters. This makes the score more consistent.
- **Final decision in code, not only in the model.** The AI recommends BID or SKIP, but **Merge AI verdict** also checks the score, focus and generic flags against the Config threshold. If the AI returns broken JSON, the project is skipped with an `ai_parse_error` flag instead of failing the run.
- **Strict JSON output.** Both AI calls use `response_format: json_object`, and the Code nodes still strip markdown fences before parsing.
- **Rate limits and retries.** The AI nodes send 2 items at a time with a 35 second gap, have a 30 second timeout, and retry on failure with a 5 second wait.
- **Safe proposals.** The proposal prompt only allows real portfolio projects and forbids made-up results. The code clamps the price to the client's budget and removes contact details, which the platform does not allow.
- **Secrets stay out of AI calls.** The API token is removed in **Normalize project**, so it is never sent to the LLM.
- **Dry run by default.** `DRY_RUN` is `true` in this export. I keep it in dry run so a human reviews each drafted bid before anything goes to a real client. Live mode is one switch in Config when needed. There is also a `SANDBOX` switch for the Freelancer sandbox API.
- **All settings in one node.** Thresholds and keywords live in **Config**, so tuning does not need any change to the logic.

## How to run it

1. In n8n, go to **Workflows > Import from File** and select `workflow.json`.
2. Create these credentials and select them on the nodes that show a warning:
   - Header Auth for Groq, with name `Authorization` and value `Bearer <your Groq key>` (used by **AI: classify & score** and **AI: draft proposal**)
   - Slack API (used by **Send a message**)
3. In **Config**, replace:
   - `YOUR_FREELANCER_TOKEN` with your Freelancer OAuth token
   - `YOUR_BIDDER_ID` with your Freelancer user ID (a number)
4. In **Send a message**, replace `YOUR_SLACK_CHANNEL_ID` or pick a channel from the list.
5. Adjust the thresholds and keywords in **Config** if needed. Set `SANDBOX` to `true` to test against the Freelancer sandbox.
6. Run it manually with `DRY_RUN` set to `true` and check the **Log DRY_RUN** and **Log SKIPPED** output. Only set `DRY_RUN` to `false` when you are happy with the proposals.

Note: the workflow also contains some disabled nodes (older fetch and filter versions, and an earlier classifier). They are not connected to the active path and are kept for reference.
