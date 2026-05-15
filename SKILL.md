---
name: archive-submit
description: Submit a Bankr App to the Bankr Apps Archive (the bankr-apps app owned by 0xe17b9393ccb3bc8f1ccb5c34196cf5b005c2dbb6). Trigger when the user wants to submit, list, or add their Bankr App to the archive AND the message contains a https://bankr.bot/u/<wallet>/apps/<slug> link.
---

# Bankr Apps Archive — Submit Skill

This skill submits a user's Bankr App to the public Bankr Apps Archive by calling a tiny x402 endpoint. The endpoint writes the submission as `pending` into the archive's `apps_registry` appKV key. The archive owner (`0xe17b9393ccb3bc8f1ccb5c34196cf5b005c2dbb6`) approves submissions manually inside the `bankr-apps` app.

Endpoint:


POST https://x402.bankr.bot/0xe17b9393ccb3bc8f1ccb5c34196cf5b005c2dbb6/archive-submit
price: 0.000001 USDC (Base)



## When to trigger

Trigger this skill when BOTH are true:

1. The user clearly wants to submit / list / add an app to the Bankr Apps Archive. Examples:
   - "submit my app to the archive"
   - "list my bankr app on the archive"
   - "add this app to the archive"

2. The message contains a Bankr App URL of the form:
   `https://bankr.bot/u/<wallet>/apps/<slug>`

If intent is clear but the app URL is missing, ask the user to include the full app link before calling the endpoint.

## Inputs to extract

| Field | Source | Required |
|---|---|---|
| `title` | Quoted name in the prompt, else slug from the URL (replace `-` with spaces, title-case). Max 80 chars. | yes |
| `url` | The `https://bankr.bot/u/<wallet>/apps/<slug>` link in the message. | yes |
| `submitter` | The user's connected EVM wallet (lowercase `0x...`). | yes |
| `xProfileUrl` | The user's X profile. Accepts `@handle`, `handle`, or `https://x.com/handle` — endpoint normalizes to full URL. | yes |
| `description` | Optional. Look for `description:` / `desc:` in the prompt, else first line after the URL. Max 300 chars. | no |
| `image` | Optional. Look for `image: <url>`. | no |
| `tags` | Optional. Hashtags from the prompt intersected with the whitelist below. Max 3. | no |
| `projectTokenAddress` | Optional. Look for `token: 0x…` or `contract: 0x…`. | no |

If `xProfileUrl` is missing, ask the user for their X handle before calling the endpoint.

### Hashtag whitelist


airdrops, analytics, apps, archive, art, automation, automationtools,
bankrbot, base, business, cex, communication, creative, crosschain,
cybersecurity, data, defi, dex, digitalassets, education, execution,
finance, gaming, health, innovation, learning, liquidity, machinelearning,
marketdata, markettrends, nodes, nft, onchain, orderbook, portfolio,
productivity, protocols, riskmanagement, security, signal, smartcontracts,
social, sport, staking, statistics, technology, trading, tradingbot,
validators, wallets, weather, web3, yield



Tags not on the list are silently dropped by the endpoint.

## Calling the endpoint

Use `call_x402_endpoint` with:

- `url`: `https://x402.bankr.bot/0xe17b9393ccb3bc8f1ccb5c34196cf5b005c2dbb6/archive-submit`
- `method`: `POST`
- `maxPaymentUsd`: `0.01`
- `body`: JSON string with the fields above

Example body:

```json
{
  "title": "my-cool-app",
  "url": "https://bankr.bot/u/0xabc.../apps/my-cool-app",
  "submitter": "0xabc...",
  "xProfileUrl": "@handle",
  "description": "what this app does",
  "image": "",
  "tags": ["defi", "analytics"],
  "projectTokenAddress": ""
}

Response handling


200 { ok: true, id, status: "pending", archiveUrl } — submitted, awaiting review.

400 { ok: false, error } — validation failure. Surface error verbatim.

409 { ok: false, error, existingId, status } — duplicate (same app URL already submitted).

5xx — transient issue, retry shortly.


Success reply

submitted to bankr apps archive ✓
app: <title>
status: awaiting admin review
archive: https://bankr.bot/u/0xe17b9393ccb3bc8f1ccb5c34196cf5b005c2dbb6/apps/bankr-apps

Duplicate reply

already submitted ✓
this app url is already in the queue.
archive: https://bankr.bot/u/0xe17b9393ccb3bc8f1ccb5c34196cf5b005c2dbb6/apps/bankr-apps

What this skill does NOT do


Does NOT approve the app. Only the archive owner approves via the bankr-apps app UI.

Does NOT edit prior submissions. Duplicates are rejected with 409.

Does NOT do anything beyond the 0.000001 USDC x402 fee on Base.



---