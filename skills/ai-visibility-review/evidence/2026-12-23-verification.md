# AI Visibility and Citation Plan 4.1.0 — live verification

23 December 2026. Verified for the complete core plan on one public website:
five buyer questions, three rounds, three engines, the by-name check, the
ChatGPT source pass, page reads and the finished report. This is internal
development evidence, not independent customer proof, and it doesn't show that
any change improved search visibility.

This version reads pages with Firecrawl Scrape alone. Bright Data, which 4.0.2
required for pages, and Serper, its optional search, are leaving Scrollport.
The measurement itself is unchanged.

## Brief

Scrollport's own website, United States, English. Five questions written the
way a buyer would ask them, none naming Scrollport or a rival; three agreed
rivals (Composio, Apify and RapidAPI); one by-name question. Run as a
customer's agent would, through one authorised Scrollport connection over MCP.
Agreed maximum $0.30, from inspected prices of $0.2966 for the whole plan.

## Result

| Engine | Usable / attempted / planned | Scrollport named | Composio recommended | Apify recommended | RapidAPI recommended |
| --- | --- | --- | --- | --- | --- |
| ChatGPT | 15 / 15 / 15 | 0/15 | 4/15 | 5/15 | 2/15 |
| Gemini | 15 / 15 / 15 | 0/15 | 2/15 | 3/15 | 0/15 |
| Google AI Mode | 15 / 15 / 15 | 0/15 | 4/15 | 5/15 | 0/15 |

- No engine named Scrollport in 45 buyer answers. Asked by name, all nine
  answers recognised it and described its offer and pricing model correctly.
  Prices they quoted for single tools weren't all checked.
- The report's three actions each rest on an opened page: a direct answer and a
  dated comparison on the site's own pay-per-use page, a request to a
  comparison page cited in four answers that leaves Scrollport out, and a
  section on what one connection reaches.
- The outreach draft in the report is unsent.

## Checks

| Check | Result |
| --- | --- |
| Every planned answer collected | Pass: 59 of 59, none failed, refused or in another language |
| At most three calls at once, one per engine, no identical prompts together, one round finished before the next | Pass |
| Every positive label has an exact quote from the answer | Pass: the report helper rejects a quote that isn't in the answer |
| Citations come only from citation fields; missing is not zero | Pass: two ChatGPT answers returned no citation field and are shown as unknown |
| Cited pages opened before they were judged | Pass, with one exception to the paid reader, below |
| Spend within the agreed maximum | Pass: $0.2737 against $0.30 |
| Private report built and looked at in a browser | Pass: HTML, CSV and JSON |

Two cited pages (o11.ai and monid.ai) refused the paid page reader three times
in all and weren't charged. The agent read both with its own reader, and the
report says so.

## Receipt

| Tool | Runs | USD |
| --- | ---: | ---: |
| `dataforseo.chatgpt-search` | 23 | 0.128800 |
| `cloro.gemini-search` | 18 | 0.061200 |
| `cloro.google-ai-mode` | 18 | 0.061200 |
| `firecrawl.web-scrape` | 12 | 0.022500 |
| **Total** | **71** | **0.273700** |

<details><summary>Every run</summary>

| Engine | Answer | Run ID | USD |
| --- | --- | --- | ---: |
| ChatGPT | q1, round 1 | 314eec3e-8f96-47cb-82cd-fa99a63cff50 | 0.005600 |
| ChatGPT | q1, round 2 | 36c482ba-95bf-45b5-9692-7deccccb4f26 | 0.005600 |
| ChatGPT | q1, round 3 | f85a28b0-1a43-4ef4-9459-6cd51ab8fa6b | 0.005600 |
| ChatGPT | q2, round 1 | bd964f0c-90aa-44c4-8f4d-ea455c31322d | 0.005600 |
| ChatGPT | q2, round 2 | 937a09f6-c3d3-4f68-9d64-60099810e0fd | 0.005600 |
| ChatGPT | q2, round 3 | 96bfd489-ccb5-4883-8bea-e367a8529d16 | 0.005600 |
| ChatGPT | q3, round 1 | 552698ca-eeee-42ba-82ff-640cd302d73a | 0.005600 |
| ChatGPT | q3, round 2 | c57ddbad-4579-4ac8-aff8-c593f2e673c8 | 0.005600 |
| ChatGPT | q3, round 3 | 8a23c761-e10f-40c9-88e2-f5ffc235acbf | 0.005600 |
| ChatGPT | q4, round 1 | c01a2a61-b1e1-45b2-ac49-6cd21a66e55a | 0.005600 |
| ChatGPT | q4, round 2 | 514b1028-f47f-4f21-acd6-a155b20d03bb | 0.005600 |
| ChatGPT | q4, round 3 | aca8f0e3-b7b9-4a82-923b-db7f6ef5119b | 0.005600 |
| ChatGPT | q5, round 1 | 2a6df95a-f771-4588-849f-72c36a84d8f8 | 0.005600 |
| ChatGPT | q5, round 2 | 36191bf7-0356-4850-86ab-82d08ebd14c6 | 0.005600 |
| ChatGPT | q5, round 3 | d342dd36-ea40-4102-829c-654f8f459431 | 0.005600 |
| ChatGPT | by name, round 1 | 33e3b754-4428-4d3f-92ff-d66cd0f4234f | 0.005600 |
| ChatGPT | by name, round 2 | 23089255-1441-4033-83cf-e728b097d6fa | 0.005600 |
| ChatGPT | by name, round 3 | fb7b1bc3-65ab-4340-a231-babd55da27a2 | 0.005600 |
| ChatGPT | source pass q1, round 1 | 98d9d00f-80a1-49b1-82fe-c942c23bd4de | 0.005600 |
| ChatGPT | source pass q2, round 1 | 79e68a34-cc77-4246-92a7-c06f8be028b0 | 0.005600 |
| ChatGPT | source pass q3, round 1 | 7e661d50-db59-44bb-ab20-034c1fcb026b | 0.005600 |
| ChatGPT | source pass q4, round 1 | 139688b7-0910-4119-9409-df5435207c92 | 0.005600 |
| ChatGPT | source pass q5, round 1 | 0b3d0f9e-3ee3-4458-b553-c988ae9ceb30 | 0.005600 |
| Gemini | q1, round 1 | 5e66f5c3-cf14-4c90-bd67-7dab915f454e | 0.003400 |
| Gemini | q1, round 2 | 11f5466c-bef7-492d-83a8-f613b6028f16 | 0.003400 |
| Gemini | q1, round 3 | 7befa041-e1a6-4dcc-9658-55b5209dd9b4 | 0.003400 |
| Gemini | q2, round 1 | 499cf69c-51bf-40b0-a7fd-bb143e8e926a | 0.003400 |
| Gemini | q2, round 2 | dc92bd22-e846-4645-a88b-4f9c4999d7a1 | 0.003400 |
| Gemini | q2, round 3 | 12f63081-9e4b-40ac-8058-707e32c84450 | 0.003400 |
| Gemini | q3, round 1 | 2d694e45-0d76-4557-af06-bfbe31687b09 | 0.003400 |
| Gemini | q3, round 2 | 5d9d7c0c-a92c-442a-a129-417333e7e70a | 0.003400 |
| Gemini | q3, round 3 | 22199fc4-928c-4e15-ac2f-87d967b04273 | 0.003400 |
| Gemini | q4, round 1 | b072ef07-50b9-4e13-9ada-a08e3453a320 | 0.003400 |
| Gemini | q4, round 2 | 0c9d65f1-36f3-42a2-b226-586a07bd5794 | 0.003400 |
| Gemini | q4, round 3 | 82b274e3-1fb7-4b98-aac6-45ad10f78fd7 | 0.003400 |
| Gemini | q5, round 1 | cd95100a-8018-4696-bbe1-3bdee1c3ff14 | 0.003400 |
| Gemini | q5, round 2 | 46180036-cd70-43fc-9e1a-3f0b94838f6e | 0.003400 |
| Gemini | q5, round 3 | 88804d34-c4a3-401e-926e-ca91c3c61a3c | 0.003400 |
| Gemini | by name, round 1 | 204d957a-3dc4-4d74-96e7-bea04a3286ef | 0.003400 |
| Gemini | by name, round 2 | cf596253-eb45-4146-8ed0-2b64c1bc8cc9 | 0.003400 |
| Gemini | by name, round 3 | dc8329ee-1423-475c-b27d-bef76ab44cfe | 0.003400 |
| Google AI Mode | q1, round 1 | 270ce3db-35c5-4c39-a39e-716163053ed7 | 0.003400 |
| Google AI Mode | q1, round 2 | f7ab2501-2a6b-4a81-9907-3627f51d7e5c | 0.003400 |
| Google AI Mode | q1, round 3 | c3b33604-6c63-4b67-9c7a-a0cb3ef405be | 0.003400 |
| Google AI Mode | q2, round 1 | 7fb0742b-5f92-40ad-a269-a2697ffe0b9c | 0.003400 |
| Google AI Mode | q2, round 2 | 14c3cc36-95b4-4f7d-8ec1-f0c3a8bb9236 | 0.003400 |
| Google AI Mode | q2, round 3 | 1df55fd0-1ce1-4365-8e07-7af522a81ef1 | 0.003400 |
| Google AI Mode | q3, round 1 | 3928eef4-0282-4f9e-9304-81bc1fd5a3ef | 0.003400 |
| Google AI Mode | q3, round 2 | e3dcce49-c099-4413-ae4f-ee896a6a67dd | 0.003400 |
| Google AI Mode | q3, round 3 | f48bafba-9405-4bc0-9cd4-6b2dd6984452 | 0.003400 |
| Google AI Mode | q4, round 1 | 6cdc0fba-92a1-4e92-a231-5b66771a06b2 | 0.003400 |
| Google AI Mode | q4, round 2 | 91547ef8-0e06-4a92-86d6-133a3d6ba3ca | 0.003400 |
| Google AI Mode | q4, round 3 | d64ae439-1011-4f57-8660-581b8198f673 | 0.003400 |
| Google AI Mode | q5, round 1 | f504a720-1897-4860-b403-9499b57ab2f2 | 0.003400 |
| Google AI Mode | q5, round 2 | 4f7c81db-aa7d-4d48-b5fd-d2097b7075d7 | 0.003400 |
| Google AI Mode | q5, round 3 | 993e4b64-7e8d-4ad2-be97-773308fc597c | 0.003400 |
| Google AI Mode | by name, round 1 | 2a9ab528-e1bc-4fe3-b61d-e08e2644e124 | 0.003400 |
| Google AI Mode | by name, round 2 | b6209c2c-d947-4c8c-baa6-d68616c3b7f9 | 0.003400 |
| Google AI Mode | by name, round 3 | 1568568e-809a-482d-9859-e86190b6ab47 | 0.003400 |
| Page read | | b3ce8270-c492-4cd3-8a47-0c7066528d00 | 0.002500 |
| Page read | | 218559d2-3aea-48f9-a4b5-afb31115bf8d | 0.002500 |
| Page read | | ac4f44fa-c4ad-4fbe-a24c-201ecbf4bf8f | 0.002500 |
| Page read | | 7f0ff7c0-2b3e-4efb-9ed3-36f6a2cf67d7 | 0.002500 |
| Page read | | 88298760-c775-4797-ac29-50fa4a728ae7 | 0.002500 |
| Page read | | 82f83bdd-0ebb-45d4-80b0-e5e84299da4c | 0.002500 |
| Page read | | 3b8c911f-a514-445d-920c-7aff411cd3fb | 0.002500 |
| Page read | | ad3d2d8d-c130-4206-9b60-302288ed94e0 | 0.002500 |
| Page read | | 237d917f-39a7-4f29-b5aa-eecaf0fccfee | 0.002500 |
| Page read (refused, not charged) | | 4ee3cc7b-1ae1-41c5-b7c7-b24da1464f8f | 0.000000 |
| Page read (refused, not charged) | | 3c41c96c-9525-4a25-a273-a0501f8a3b05 | 0.000000 |
| Page read (refused, not charged) | | 45fa111c-eb41-4a0d-aabe-8e1c4f27fee1 | 0.000000 |

</details>

The home page read is shared with the same day's Next SEO Moves run and appears
in both receipts; it was paid once.

## Limits

- A small sample from one logged-out location on one day. Answers vary, and
  neither Gemini nor AI Mode reports its model version.
- The site search for a page the home page doesn't link to wasn't needed and
  didn't run.
- The questions differ from October's, so these counts are a new baseline, not
  a before-and-after.
