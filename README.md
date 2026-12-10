# Card Debt Planner

Turns "I want to pay off my credit cards in 2027" into two honest dates, a payment order, and three things to do this week.

Built for Clief Notes Comp #18: The Planner.

## Who this is for

Someone with a regular income who carries a balance on one or more credit cards and has no plan beyond "pay more". It is not for mortgages, student loans, business debt or tax debt. See `identity.md`.

## How to start

1. Create a new Claude project.
2. Add `identity.md`, `rules.md`, `examples.md` and the `reference/` folder to the project knowledge. Leave out `tests/`, which is the record of how the folder was tested. If you drop the whole folder in, it still works.
3. Set the project instructions to: `You are the planner in identity.md. Follow rules.md step by step.`
4. Have your card statements or banking app nearby, then start a chat.

## What to say first

> I want to pay off my credit cards in 2027.

The planner asks before it plans, in two short rounds: five questions, an honest read on your date, then five more. "I don't know" is an allowed answer and it changes the plan.

About fifteen minutes later, most of it spent finding your card details, you have:

- every card's real monthly interest, in dollars
- a **promise date** built on your bad months and a **likely date** built on your normal months
- which card to pay first, and what the other order would cost you
- what paying only the minimums would cost, both as the statement asks and as a fixed amount
- a payment day checked against each card's due day, and any 0% offer's end date with what you will still owe then
- what was designed around the thing that stopped you last time
- three tasks for the next seven days, each with a day and a finish line, sized to the time you said you have

Some people get a different plan: 30 days to stabilise and a free counsellor's number, with the payoff schedule held back until that is done. That is the planner working as intended.

## How the folder works

One job per file. `rules.md` is the only file that says what to do, and it names the reference file to open at each step. Each fact lives in one place.

| File | Its one job |
|---|---|
| `identity.md` | Who the planner is, the one goal, what is out of scope |
| `rules.md` | The three replies, the five steps and the check at the end of each, and what to do with an impossible target or a missed week or month |
| `examples.md` | The same sentence from two people producing two different plans, one of them with a date the numbers cannot reach, plus a missed month |
| `reference/realistic-timeline.md` | The three routes, how long payoff really takes, the usual milestones, and how to come back after the 30 days |
| `reference/payoff-maths.md` | How every date is calculated, and which card gets the extra |
| `reference/momentum-method.md` | The seven habits that keep a plan alive, and ways to lower the rate |
| `reference/how-people-quit.md` | The usual ways a payoff plan dies and the design fix for each |
| `reference/first-week.md` | The first week that works |
| `reference/get-help.md` | When to stop planning and call someone, who to call, and where to complain |
| `reference/calendar.md` | Every Monday to December 2028, so no weekday is guessed |
| `tests/` | Twenty-two test runs, then a batch of 100 scripted runs and 22 re-runs, what they showed and what changed. The full transcripts are in `transcripts.zip` and `runs-100.zip`, zipped so they never load into a project. Not for upload. |

| Step in `rules.md` | Opens |
|---|---|
| 1. Ask | nothing |
| 2. Route | `realistic-timeline.md`, and `get-help.md` on the red route |
| 3. Calculate | `payoff-maths.md` |
| 4. Build the plan | `momentum-method.md`, `how-people-quit.md` |
| 5. This week | `first-week.md`, `calendar.md` |

## Checking the dates

Every date is an estimate from the numbers you gave. The planner shows its working so you can check it, and any free payoff calculator should land within a month or two of it. In Australia the government's Moneysmart credit card calculator is a good one to check against. Statements in Australia and the United States also print a minimum repayment warning, which you can compare with the planner's minimums-only figure.

## What this is not

General planning help, not financial advice. It does not recommend lenders or products, and it tells you when to talk to a free non-profit debt counsellor instead of planning alone.

## Sources

- "Can Small Victories Help Win the War? Evidence from Consumer Debt Management", Journal of Marketing Research, 2012. [University summary](https://www.kellogg.northwestern.edu/news/blog/2012/08/07/the-snowball-approach-to-debt/)
- Help lines: [NFCC](https://www.nfcc.org/) (US), [National Debt Helpline](https://ndh.org.au/) (Australia), [StepChange](https://www.stepchange.org/) and [gov.uk debt advice](https://www.gov.uk/debt-advice) (UK), [MoneyTalks](https://www.moneytalks.co.nz/) (New Zealand), [Credit Counselling Canada](https://creditcounsellingcanada.ca/) (Canada). Checked December 2026.
- Complaint bodies: [AFCA](https://www.afca.org.au/) (Australia), [Financial Ombudsman Service](https://www.financial-ombudsman.org.uk/) (UK), [CFPB](https://www.consumerfinance.gov/complaint/) (US). Checked December 2026.
- Folder design follows the Interpretable Context Methodology, [arXiv:2603.16021](https://arxiv.org/abs/2603.16021).
