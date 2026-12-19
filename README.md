# Commitment simulator · Parasail

**Price the idle hours before reserving GPUs.** An infrastructure buyer can test a fixed commitment against demand they can actually use. The quote keeps unused capacity visible.

[Open the interactive concept](https://shalaka003.github.io/parasail-capacity-quote/) · [One-page proposal](brief.pdf) · [Product reference](https://www.parasail.io/)

![Interactive preview of Commitment simulator](preview.png)

## Try both paths

Start in **H100 pool · Monthly quote**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Keep usage pricing | At $2 per hour the flexible bill is $14,000. A $15,000 commitment costs $1,000 more. |
| Compare commitment | At 8,000 hours flexible use costs $16,000. A $15,000 commitment saves $1,000 if that capacity is usable. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

At the quoted rates the commitment breaks even at 7,500 hours. I’d check accelerator type, region, uptime, pricing above the minimum and delivery dates with each provider before comparing quotes. Negative cost differences are savings.

## Pilot and rollback

**Primary measure** · Realized cost per utilized GPU hour

Replay four weeks of provider records by GPU type. Compare spend per usable hour, including unused capacity. Ask Finance to verify the minimum against invoices. Reopen negotiations if demand falls below break-even or capacity fails testing.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Parasail. No production connections, transactions or live writes.
