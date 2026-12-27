# The Data Merchants

**How AI labs buy training data and find out whether it improves a model**  
[Dipankar Sarkar](https://github.com/dipankar) and IPTO contributors · Second edition · December 2026

[Download the 79-page PDF](https://github.com/ipto-ai/the-data-merchants/releases/download/v2.0.0/the-data-merchants.pdf) · [Read on GitHub](the-data-merchants.pdf) · [First edition](https://github.com/ipto-ai/the-data-merchants/releases/tag/v1.0.0)

[Changelog](CHANGELOG.md) · [Release plan](RELEASES.md) · Related resources: [Human Feedback](https://github.com/ipto-ai/awesome-human-feedback#readme) · [Agent Evaluation](https://github.com/ipto-ai/awesome-agent-evaluation#readme)

[Shared IPTO roadmap](https://github.com/ipto-ai/.github/blob/main/ROADMAP.md#one-delivery-across-11-projects) · [Calculate when a smaller delivery saves the buyer money](https://github.com/ipto-ai/the-data-merchants/issues/43)

<img src="cover.png" width="290" alt="The Data Merchants, second edition">

An AI assistant pays a supplier twice. Should the lab buy demonstrations from accountants, commission a simulation, change how it scores decisions or fix the product?

This open book follows a fictional lab from its first failure to a renewal decision. It examines what large labs disclose about sourcing reinforcement learning tasks, what Mercor and its peers offer, and how a buyer can test the result. Public evidence, supplier claims and invented deal terms are identified separately.

**What would a high-quality supply network deliver?** [Chapter 9](chapters/network.tex) follows an accountant's example into a lab and a correction back through the network. It includes a sample delivery note, five acceptance checks and a reproducible [RL-studio](https://github.com/ipto-ai/RL-studio) finance exercise. The network is a proposal. The exercise uses public fictional data.

## Try Chapter 9 with the tools

An invoice number ends in `-R`. Is this a second delivery or a reminder for a bill that was already paid? In the [fictional finance cases](https://github.com/ipto-ai/RL-studio/blob/v0.1.0-alpha.2/examples/finance.csv), the shipment and payment records settle the question. Try deciding what evidence you would require before looking at the answer.

**Start with one app.** Download [RL-studio](https://github.com/ipto-ai/RL-studio/releases/tag/v0.1.0-alpha.2), open **Sandbox → Finance**, select **12 epochs** and choose **Run baseline**. The book reports 9 correct decisions on 12 held-out cases. The policy made 432 training decisions because it saw 36 cases twelve times. How many independent examples would you pay for?

**Follow the same file from contributor to lab.** Use the `examples/finance.csv` in the extracted RL-studio CLI package. Keep the original bytes throughout.

| Step | What to try | Evidence to keep |
| --- | --- | --- |
| Describe a decision | In [DMT Mobile](https://ipto-ai.github.io/dmt-mobile/), write a fictional note explaining why a reminder should be held. Save a copy separately from the CSV. | The evidence available at decision time and who reviewed it. |
| Prepare an offer | Import the CSV into [DMT desktop](https://github.com/ipto-ai/dmt#readme). Check the 48 rows and three columns. Create a research offer with fictional contact details and terms for local training and evaluation. | Export the offer as `finance-offer.json`. A contributor still needs authority to grant those terms. |
| Check delivery | Use [DMT CLI](https://github.com/ipto-ai/dmt-cli#readme) to compare the received CSV with the offer. Change one amount in a copy and repeat the check. | The original should match. The edited copy should fail even if its row count stays the same. |
| Test the policy | In [RL-studio](https://github.com/ipto-ai/RL-studio#use-your-own-data), use `context` as the observation and `action` as the target. Keep `rationale` out of the observation. | Record the split, training decisions and held-out result separately. |

With both CLIs on your path and the offer beside the `examples` directory, run these commands from the RL-studio package directory. Confirm training permission independently before the second command.

```sh
dmt-cli verify finance-offer.json examples/finance.csv
rl-studio train examples/finance.csv --offer finance-offer.json --epochs 12 --allow-training
```

**At the renewal meeting**, ask how much a false approval costs compared with a delayed payment. The public exercise measures one-step decisions. Estimating savings would require loss data and fresh, protected evaluation cases. The tools leave purchasing, payment and correction agreements to the people involved.

For further reading, follow [data provenance](https://github.com/ipto-ai/awesome-ai-data-provenance#readme) for the delivery record, [human feedback](https://github.com/ipto-ai/awesome-human-feedback#readme) for reviewer disagreement, [RL environments](https://github.com/ipto-ai/awesome-rl-environments#readme) for tasks with multiple steps and [agent evaluation](https://github.com/ipto-ai/awesome-agent-evaluation#readme) for the acceptance test.

## Contents

1. [The Last Slot on the Training Calendar](chapters/opening.tex) — diagnose the failure.
2. [What the Labs Buy](chapters/markets.tex) — read the evidence from OpenAI, Anthropic and Google DeepMind.
3. [Buying a Place to Practice](chapters/players.tex) — compare Mercor, Scale AI, Surge AI, Turing, Invisible and Handshake.
4. [The Price of a Useful Failure](chapters/deal.tex) — compare three bids and audit a paid pilot.
5. [Who Had Permission to Teach?](chapters/privacy.tex) — follow rights, pay and withdrawal.
6. [The Result That Came in at Four](chapters/health.tex) — commission clinical judgement.
7. [The Editor Who Voted Twice](chapters/creative.tex) — interpret conflicting preferences.
8. [Buying the Same Mistake Twice](chapters/ai.tex) — test a software environment and its grader.
9. [The Delivery a Lab Can Check](chapters/network.tex) — document and correct a delivery.
10. [The Renewal Meeting](chapters/reckoning.tex) — decide what is worth buying again.

[Buyer’s field sheet, exercise and glossary](chapters/worksheet.tex)

## Reproduce and contribute

Run `tectonic the-data-merchants.tex` from the repository root. [Contributing](CONTRIBUTING.md) · [Credit and bylines](CREDITS.md) · [Open research questions](https://github.com/ipto-ai/the-data-merchants/issues) · [IPTO roadmap](https://github.com/orgs/ipto-ai/projects/1)

Published by [IPTO](https://github.com/ipto-ai), which builds tools in this market. Prepared with AI assistance. Original text and layout are licensed under [CC BY 4.0](LICENSE). Third-party materials retain their own rights.
