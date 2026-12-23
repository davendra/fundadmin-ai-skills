---
title: "Worked examples with synthetic documents"
description: "Synthetic inputs paired with saved draft reports: an LPA review, capital calls, a wire change email, subscription and ERISA evidence, and KYC tracking."
---
# Worked examples

See what goes into a review and what comes out. These examples on [fundadmin.dev](https://fundadmin.dev/#examples) use synthetic documents and saved draft reports. They illustrate particular runs, not guaranteed detection rates or approval to act.

| Example | Input | Saved output |
|---|---|---|
| LPA review | [Sample LPA](https://fundadmin.dev/examples/lpa-review/input.pdf) | [Review report](https://fundadmin.dev/examples/lpa-review/report.pdf) |
| Capital call with discrepancies | [Capital call](https://fundadmin.dev/examples/capital-call/input.pdf) | [Review report](https://fundadmin.dev/examples/capital-call/report.pdf) |
| Capital call control | [Capital call](https://fundadmin.dev/examples/capital-call-clean/input.pdf) | [Review report](https://fundadmin.dev/examples/capital-call-clean/report.pdf) |
| Wire change email | [Sample email](https://fundadmin.dev/examples/wire-change-email/input.md) | [Review report](https://fundadmin.dev/examples/wire-change-email/report.pdf) |
| Subscription and ERISA evidence | [Subscription](https://fundadmin.dev/examples/subscription-erisa/input.pdf) | [Review report](https://fundadmin.dev/examples/subscription-erisa/report.pdf) |
| Fund-wide KYC tracking | [Sample evidence](https://fundadmin.dev/examples/kyc-tracker/input.pdf) | [Review report](https://fundadmin.dev/examples/kyc-tracker/report.pdf) · [Excel tracker](https://fundadmin.dev/examples/kyc-tracker/tracker.xlsx) |

## Read the findings alongside the source

Start with the report's key issues, then open the cited source page or clause. Check whether each statement is a document fact, a calculation, an assumption or an unresolved question. A clean control still needs human review; a completed draft never authorises a payment or admits an investor.

For LPA reviews, the [favourability score](/agents#the-score) is separate from evidence coverage. Missing dimensions leave the aggregate unavailable.

## Try it yourself

Follow the [quick start](/guide/quick-start) to run a review in your own approved host. The [sample library](/guide/samples) includes 24 synthetic inputs. Results can differ with the host, model, supplied evidence and available tools; use the [output guide](/guide/outputs) to check the saved report and its evidence sidecar.
