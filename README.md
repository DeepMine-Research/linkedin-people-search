# LinkedIn People Search Scraper

## Switch from HarvestAPI in 10 seconds

**From $0.12/1K people, all-in, $0 start, no login. 26x cheaper with full profiles than the most used LinkedIn people search scraper on Apify.** Change one Actor ID, then fill in the fields below:

```diff
- run = client.actor("harvestapi/linkedin-profile-search").call(run_input=run_input)
+ run = client.actor("deepmine/linkedin-people-search").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/linkedin-people-search -->
| Price per 1,000 people | This Actor | `harvestapi/linkedin-profile-search` | Cheaper |
| --- | ---: | ---: | ---: |
| Free | **$0.15** | $4.00 | 26x |
| Starter | **$0.15** | $4.00 | 26x |
| Scale | **$0.12** | $3.60 | 30x |
| Business | **$0.12** | $3.20 | 26x |
| Start fee | **$0** | None listed | |

USD per 1,000 people, Apify Store list prices checked December 24, 2026. The other column is its full profile charge; it also charges for each search page. The headline is the smallest gap of the four plans, rounded down. You need an Apify account and token to run it.

**Input mapping:** put the role in `title`, the place in `location`, the employer in `company`, anything else in `keywords` and the limit in `maxResults`. Turn on `enrichProfiles` to open each full public profile at no extra charge. Not offered: emails and phone numbers.

**Ready to import:** the [n8n workflow](n8n/workflow.json) and [MCP config](mcp/config.json) in this repo. More n8n, Make and MCP files are in [our templates](https://github.com/Preternix/apify-n8n-templates) and on [preternix.com](https://preternix.com/templates/). See also the [Actor's page](https://preternix.com/scrapers/linkedin-people-search/) there.

Find public LinkedIn profile listings by job title, company, or location. These examples call the hosted [Apify Actor](https://apify.com/deepmine/linkedin-people-search) and return its default dataset as JSON.

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

## Copy-paste quickstart

Each snippet runs [LinkedIn People Search Scraper](https://apify.com/deepmine/linkedin-people-search) by its permanent Actor ID, `JTeKBhfN3dd73nXpC`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("JTeKBhfN3dd73nXpC").call(  # LinkedIn People Search Scraper
    run_input={
        "title": "Product Manager",
        "location": "Seattle",
        "maxResults": 5,
        "enrichProfiles": False,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.mts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('JTeKBhfN3dd73nXpC').call( // LinkedIn People Search Scraper
  {
    title: 'Product Manager',
    location: 'Seattle',
    maxResults: 5,
    enrichProfiles: false,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/JTeKBhfN3dd73nXpC/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Product Manager","location":"Seattle","maxResults":5,"enrichProfiles":false}'
```

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/JTeKBhfN3dd73nXpC/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"title\":\"Product Manager\",\"location\":\"Seattle\",\"maxResults\":5,\"enrichProfiles\":false}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "703d7385-2376-5910-81ee-ba1843468de7",
      "name": "LinkedIn People Search Scraper",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/JTeKBhfN3dd73nXpC/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"title":"Product Manager","location":"Seattle","maxResults":5,"enrichProfiles":false}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-linkedin-people-search": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/linkedin-people-search"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 24, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, 5 people from search results only.
- [`sales-leaders-austin.json`](examples/presets/sales-leaders-austin.json): 25 sales vice presidents in Austin, search fields only.
- [`enriched-ceos.json`](examples/presets/enriched-ceos.json): 10 Berlin CEOs with full public profiles (adds the opened profile charge).

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/linkedin-people-search` works too (`deepmine~linkedin-people-search` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell from your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one command from the repository root. Each starts a separate, billable run.

| Client | Command |
| --- | --- |
| [Python 3.10+](examples/python/run.py) | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | `bash examples/curl/run.sh` |

Append `--dry-run` to preview the input without a token or network request. To use your own input, pass its JSON file path as an argument. For runs that take longer than five minutes, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the finished run’s dataset.

<details>
<summary>Call the API directly</summary>

Run from the repository root with `APIFY_TOKEN` set. Each snippet uses the same example input.

**Python**

```python
import json
import os
from pathlib import Path
from urllib.request import Request, urlopen

request = Request("https://api.apify.com/v2/acts/deepmine~linkedin-people-search/run-sync-get-dataset-items",
                  data=Path("examples/input.json").read_bytes(),
                  headers={"Content-Type": "application/json"})
request.add_unredirected_header("Authorization", f"Bearer {os.environ['APIFY_TOKEN']}")
with urlopen(request, timeout=310) as response:
    print(json.load(response))
```

**JavaScript (Node.js)**

```javascript
import { readFile } from 'node:fs/promises';

const response = await fetch('https://api.apify.com/v2/acts/deepmine~linkedin-people-search/run-sync-get-dataset-items', {
  method: 'POST',
  headers: { Authorization: `Bearer ${process.env.APIFY_TOKEN}`, 'Content-Type': 'application/json' },
  body: await readFile('examples/input.json'),
  redirect: 'error',
});
if (!response.ok) throw new Error(`Apify returned HTTP ${response.status}`);
console.log(await response.json());
```

Save the JavaScript as an `.mjs` file and run it with Node.js.

**curl (Bash)**

```bash
curl --disable --silent --show-error --fail --max-time 310 \
  --header 'Content-Type: application/json' --header @- \
  --data-binary @examples/input.json \
  'https://api.apify.com/v2/acts/deepmine~linkedin-people-search/run-sync-get-dataset-items' <<< "Authorization: Bearer ${APIFY_TOKEN:?Set APIFY_TOKEN}"
```

</details>

## Example input

Find up to five product managers in Seattle without opening each profile for extra details. See the [input form](https://apify.com/deepmine/linkedin-people-search/input-schema) for more options.

```json
{
  "title": "Product Manager",
  "location": "Seattle",
  "maxResults": 5,
  "enrichProfiles": false
}
```

## Output fields

Selected fields from the hosted dataset definition. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `fullName` | Profile display name |
| `headline` | Public headline |
| `jobTitle` | Reported job title |
| `currentCompany` | Reported current company |
| `location` | Profile location |
| `profileUrl` | Public profile URL |

## Pricing

USD per 1,000 events, checked December 24, 2026. Your Apify plan sets the price. Check [current pricing](https://apify.com/deepmine/linkedin-people-search/pricing) before running at scale.

| Event | Free | Starter | Scale | Business | Platinum | Diamond | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Person | $0.15 | $0.15 | $0.12 | $0.12 | $0.12 | $0.12 | One person delivered to the dataset. Each person is charged once per run. If a completed run finds no matching people, one no-results row is charged at the same rate. Invalid input and failed lookups with no delivered results are not charged. |

## MCP

Merge the `mcpServers` entry from [this config](mcp/config.json) into your Claude Desktop or Cursor configuration. Replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` and requires Node.js 22 or later.

```json
{
  "mcpServers": {
    "linkedin-people-search": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/linkedin-people-search",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Find five product managers in Seattle without profile enrichment. Return roles, companies, and URLs.

## n8n

Import [workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to fetch the example dataset.

The companion examples use the [MIT License](LICENSE).
