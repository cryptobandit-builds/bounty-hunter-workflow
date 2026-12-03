# Vetting Checklist

Run this against the **live** issue or contest page, never against a
third-party listing or a summary. A listing is a lead, not a fact. Most leads
should fail; a short list of survivors is a good outcome.

## Must confirm (all of these)

- [ ] **Open.** The issue or contest is still open and the deadline has not passed.
- [ ] **Unassigned or winnable.** No one is formally assigned, or the maintainer
      says anyone may submit. Check for "claimed", "working on it", linked PRs.
- [ ] **Real, escrowed amount.** The amount is stated by the sponsor or maintainer,
      and funds are held by the platform or clearly committed. If you cannot
      verify an amount, write "unverified". Never invent or round up figures.
- [ ] **No clear winner already.** Read every linked PR and comment. If a good
      PR is already approved or near-merge, skip it.
- [ ] **Maintainer activity.** Recent commits, recent merges, maintainers who
      reply to issues and PRs within days or weeks. A silent repo will not pay you.
- [ ] **Payout path is clear.** How and when payment happens, what forms are
      required, and whether the platform has a history of paying.
- [ ] **Scope fits you.** Language, stack and size are things you can finish
      well and test locally within the time available.
- [ ] **Rules allow you.** Eligibility, region, age, AI-assistance policy and
      licence requirements permit your submission.

## Red flags (usually walk away)

- Any **upfront fee**, "verification deposit", or paid entry to claim a bounty.
- **Agents-only** organisations or boards that exist to farm automated PRs.
- **Unescrowed micro-bounties**: tiny amounts promised in a comment with no
  platform holding funds.
- **Aggregators** that repost other people's bounties. Go to the original.
- Dozens of competing AI-written PRs already open on the same issue.
- Maintainers who have publicly complained about low-quality submissions on
  this repo and have not reopened bounties.
- Vague acceptance criteria that the maintainer keeps changing.
- Requests to share credentials, install unknown software, or run unreviewed
  code outside a sandbox.
- Pressure language: "act now", "limited slots", guaranteed payouts.

## Scoring (optional)

Give each survivor 0-2 on: amount verified, competition level, maintainer
responsiveness, fit, effort. Work the highest total. If nothing scores well,
the right answer is "no go today".

## Output of vetting

For each candidate, record: link, verified amount (or "unverified"), status,
competition summary, maintainer activity, go / no-go, and the one next step.
