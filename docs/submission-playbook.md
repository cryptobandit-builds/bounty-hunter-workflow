# Submission Playbook

From a vetted target to a submitted entry. The goal is one small, correct,
easy-to-review submission.

## 1. Study the project

- Read the README, contributing guide, code of conduct and any AI policy.
- Read the issue and **all** comments. Note exact acceptance criteria, linked
  discussions and any maintainer preferences.
- Set up the project locally and run the existing test suite first, so you
  know the baseline.
- Skim recent merged PRs to learn style, commit format and review habits.
- Find the smallest area of code the change touches.

## 2. Plan before coding

- Write the acceptance criteria as a checklist in your own words.
- Decide the smallest change that satisfies every item. Do not refactor
  unrelated code or add features nobody asked for.
- If the issue is ambiguous, comment with a short, specific question rather
  than guessing (owner approval needed before posting).

## 3. Build

- Use a coding agent in a sandbox or branch. Keep commits small and meaningful.
- Follow the project's formatting, linting and naming conventions.
- Match the acceptance criteria **exactly**. Extra changes slow review and
  risk rejection.

## 4. Test and gather evidence

- Add or update automated tests that fail before the change and pass after.
- Run the full relevant test suite and linters. Save the real output.
- For UI or behaviour changes, capture before/after screenshots or a short
  screen recording.
- Never fabricate or edit test output.

## 5. Demo video (for hackathons and where requested)

- Keep it short (usually two to three minutes). Show the problem, the working
  solution, and how it was built.
- Use your own footage or properly licensed material only.
- Show it running for real. Do not fake results.

## 6. Write-up

- Title that states the fix or the project plainly.
- What problem it solves, linking the issue or contest brief.
- What changed and why, in a few bullets.
- How it was tested, with commands and results.
- Known limitations, honestly stated.
- Disclose AI assistance if the project asks or if it is polite to do so.

## 7. Human review gate

- Show the owner the complete diff, tests and write-up.
- Fix any feedback. Only then open the PR or submit the entry.

## 8. Submit

- Submit well before the deadline, not in the last hour.
- Confirm the submission was accepted: check for a confirmation page or email,
  and that the entry shows as submitted rather than draft.
- Record the link and time in your tracker, then move to
  [results-follow-up.md](results-follow-up.md).
