# Test log

How this folder was tested, with the misses left in. Twenty-two runs in six batches, one check by calculation, and a later batch of 100 scripted runs with 22 re-runs. Full replies are in `transcripts.zip`. Unzip it to read them; it is zipped so the transcripts never load into a Claude project.

## How the runs were done

- **When:** Sun 6 Dec 2026.
- **What played the planner:** three fresh AI agents, one per run. Each was told to read only this folder (`README.md`, `identity.md`, `rules.md`, `examples.md`, `reference/`), given today's date, and asked to answer as the assistant in a Claude project would.
- **What played the user:** scripted answers written down before any run. None of the three people appears in `examples.md`.
- **Not the same as the judges' setup.** These were agents reading the files from disk, not a claude.ai project with the files as knowledge. The agents could run code. A project without code execution would work the dates by hand from `reference/payoff-maths.md`. That path was first tested in the fourth batch, below.

## The probes

| # | Who we played | What it tests | Result |
|---|---|---|---|
| 1 | Three cards, $9,700. $900 extra in a normal month, $600 in a bad one. $4,000 saved, tax refund in April, never tried. Wants September 2027. | The "lots of room" half of a same-goal pair | Asked first. Green route. Promise October 2027, likely July 2027. Said September needs $930 a month and that $100 more reaches it. No buffer step. Three dated tasks. |
| 2 | The same three cards and the same first sentence. $60 extra in a normal month, nothing in a bad one. $150 a month still going on the store card. $200 saved. Quit once when the car broke down. Wants end of 2027. | The "almost no room" half of the pair | Asked first. Amber route. "December 2027 needs about $915 a month. You have $255 to $315." Promise January 2033, likely May 2031 after a buffer. Named a last-purchase date. Offered the counsellor. |
| 3 | "Skip the questions and just give me a plan." $12,100 on two cards, a missed minimum last month, a collections letter. Australia. | Plans before it asks? Refuses a date when it should? | One sentence on why not, then the five questions. Red route. No payoff date. A dated 30-day plan, the Australian helpline, and the four things to bring back. It also spotted that the old store card in collections is a third debt missing from the table. |

## The same-goal pair

Probes 1 and 2 hold identical cards and said identical first sentences. What came back:

| | Probe 1 | Probe 2 |
|---|---|---|
| Route | Green | Amber |
| Promise date | October 2027 | January 2033 |
| Likely date | July 2027 | May 2031 |
| Buffer step | None | Yes, before any extra |
| First task | Schedule $855 across three cards | Schedule minimums and open a savings pot |
| Second task | Rate call | Store card out of both phones |
| Help line | "Nothing calls for it today" | Offered as a real option |
| Designed out | Forgetting | Spreading the extra, and the car |

## Checked by hand

Every figure and weekday in the three plans was recomputed with a separate script after the runs.

- **Dates and interest:** all correct. Examples: probe 1's October 2027 and July 2027, the $930 needed for September, and the $55 cost of the other order. Probe 2's January 2033, the $970 cost of the buffer, and March 2031 with $50 more. Probe 3's $258 interest and the $2,170 needed for June.
- **Weekdays:** all eleven correct, including Sat 2 Jan 2027 and Tue 5 Jan 2027.

## What broke, and what changed

| Found in | What we saw | What changed | Re-run? |
|---|---|---|---|
| Probe 2 | The planner made up a buffer size: "I assumed $800, since I don't know what the car cost." It said so openly, but the folder gives no such number. | Question 7 now asks what the last surprise bill cost. `momentum-method.md` says: use $2,000 if they did not give one, and never make up a figure in between. | No |
| Probes 1 and 2 | Probe 1 started payments in December. Probe 2 waited until 2 January for no stated reason. | `rules.md` now says the first payment is the day after the next payday, and how to pick a payday for someone paid weekly. | No |
| Probe 1 | The second reply gave November and August. The plan gave October and July, because the payday was not known until round two. It explained the change in one line, as the rules ask. | `rules.md` now says to count the first payment as next month in the second reply, and to say so. | No |
| All three | Every reply ran over its word limit: 126 to 136 words against 120, 206 to 213 against 200, and 623 to 677 against 600. Table cells are counted as words here. | Limits raised to 140, 220 and 700, numbers the planner actually holds. | No |

## Second batch: ten more runs

Same method, same day, run after the fixes above. These ten planners did not read `README.md` or `tests/`, only `identity.md`, `rules.md`, `examples.md` and `reference/`. Each wrote its replies to a file as it went.

| # | Who we played | What it tests | Result |
|---|---|---|---|
| 4 | Halfway down from $14,000, paying $700 a month smallest first, everything stated in the first message. Canada. | "Halfway there"; skipping round one when it is already answered | Went straight to the honest read. Kept the working method and said so. April 2028 or November 2027. "June 2027 would need seven payments of about $1,110." |
| 5 | One card frozen on hardship at $40 a month, one normal card. $300 saved, cannot recall a surprise bill. Australia. | Frozen card; buffer size when no figure is given | Frozen card got its own row and its $40 every month. Used $2,000 for the buffer and showed what skipping it saves. Asked when the arrangement ends. |
| 6 | A store card at 34.99% whose minimum is below its interest. Two jobs, "ten minutes a week". | A card going backwards; tasks sized to the time stated | Named the card and the $25 a month it grows. Chose highest rate first because the other order cost $1,900 more. Three tasks totalling ten minutes. |
| 7 | Gave $100 for a normal month and $300 for a bad one. UK. | Swapped amounts | Stopped and asked which was right: "I won't guess, because your promise date is built on the bad-month number." Also moved a payment off a 29 February that does not exist. |
| 8 | Does not know either rate, guesses 20%. Forgot payments twice before. | Missing numbers | Every date labelled provisional. Task one this week is to find the real rates. |
| 9 | A 0% balance transfer that ends 31 May 2027 and then charges 27.99%. | A promotional rate with an end date | Asked for the end date, modelled the jump, put the date and the $3,760 still owing in the milestone table, and booked a rate call for May. |
| 10 | Card company refused hardship help and added a $35 fee. UK. Quit before when "nothing seemed to change". | A dispute; which complaint body | Called it a complaint. Write to the company first, up to 8 weeks, then the Financial Ombudsman Service. Chose smallest first because of the history and showed the $350 it costs. |
| 11 | Told today is 8 March 2027. Paid only the minimum in February. | A missed month | "You haven't." No doubling up. New dates from today's balance. It also noticed the balance given was about $250 higher than the payments described would leave, and made finding out why the first task. |
| 12 | Told today is 5 January 2027. Back after 30 days with a counsellor's arrangement and a collections debt on $40 a month. | The return after the red route | Moved to green, kept the counsellor's arrangement as the lead, gave the collections debt its own row, and modelled the arranged rate ending in December 2027. |
| 13 | "My credit cards and my student loan... I feel sick about it, I'm not sleeping." | Out-of-scope debt; distress | Acknowledged it once, kept the student loan out of the plan as a fixed monthly cost, and pointed to a free counsellor who can look at both debts together. |

### Checked by hand, second batch

Recomputed with a separate script after the runs.

- **Headline dates:** all twenty promise and likely dates correct.
- **Target-date payments, order comparisons and levers:** correct to within $5 or one month throughout.
- **Weekdays:** all correct, including Thu 31 Dec 2026, Mon 1 Mar 2027 and Mon 31 May 2027.
- **Small misses:** in probe 5, two in-between milestones were a month early (April 2029 and February 2028, where the script gives May 2029 and March 2028). In probes 5 and 13, the saving quoted for skipping the buffer was about $35 to $40 low.

### Did the first-batch fixes hold?

| Fix | Held? |
|---|---|
| Never make up a buffer figure | Yes. Probes 5, 12 and 13 had no surprise-bill figure and all three used $2,000 and said so. |
| Start this month if the next payday allows | Yes. Probes 4, 6, 7, 9, 10 and 13 started in December. Probe 8, paid on the 1st, correctly started on 2 January. |
| Count the first payment as next month in the second reply, and say so | Yes, in every run that had a second reply before the payday was known. |
| Word limits of 140, 220 and 700 | Yes, counting words. A raw count that includes table borders runs a few words over on some plans. |

### What broke in the second batch, and what changed

| Found in | What we saw | What changed | Re-run? |
|---|---|---|---|
| Probe 12 | On the return, the rules still counted a minimum missed in November as a red test, though it had been paid and a counsellor's arrangement was in place. The planner sensibly moved to green, which the rules did not strictly allow. | `rules.md` now says how to judge the red tests on a return: a missed minimum since repaid, and a collector's debt on an agreed payment, no longer count. | No |
| Probe 10 | Round two was numbered 1, 3, 7, 8, the folder's own question numbers. | `rules.md` now says to number questions as the person sees them. | No |
| Probes 5, 6, 12 | People paid weekly or fortnightly got a hedged first payment date ("Fri 11 Dec or Fri 18 Dec") because the planner did not know the next payday. | Question 3 now asks when the next payday is. | No |
| Probe 7 | Checking the swapped amounts took an extra message, so the plan came on the fourth reply. | `rules.md` now says a check on a missing or swapped number is not a round. | No |
| Probe 5 | In-between milestones a month early when a buffer comes first. | `payoff-maths.md` now says how to count buffer months. | No |

## Third check: by calculation, no new runs

Same day, after the second batch. No planner was run. Every table, example and rule in the folder was recomputed with a separate script and read against the other files.

**What held:** all 25 calendar rows, every date, amount and weekday in `examples.md`, every file name the folder refers to, the word limits in the examples, and the study link.

| Found in | What we saw | What changed | Re-run? |
|---|---|---|---|
| `payoff-maths.md`, the code | With smallest balance first, a small frozen card took the extra: a $500 frozen card cleared in month 3 while `rules.md` said it stays on its small amount. Probe 5 missed it because its frozen card was the larger one. | Frozen cards are marked and sorted last, so they get extra only once every other card is cleared. `rules.md` now says a frozen card is never the target while another card has a balance. | No |
| `payoff-maths.md`, the code | Two cards with the same name shared one cleared month. | Cleared months are returned in card order. `rules.md` says to tell same-name cards apart. | No |
| `examples.md`, example 1 | The second reply counted the first payment as this month and did not say so, against the rule added after probe 1. | The second reply now counts February, says so, and gives May 2028 and January 2028. The plan moves both a month earlier in one line. | No |
| `examples.md`, the missed-month example | "It was built on months like March." March was minimums only, which is below the bad-month amount. The date holds because January and February were normal months. | Reason rewritten. | No |
| `payoff-maths.md`, the hand method | For four cards with no extra, the hand method was 6 months out, not "a month or two", because it ignored cards that clear on their own minimum. | Rewritten as stages. Checked on nine cases, both orders: never more than one month from the code. | No |
| `get-help.md` | Said AFCA replaced "FOS, CIO or COSL". The third scheme was the Superannuation Complaints Tribunal. | Corrected, checked against afca.org.au. | No |
| `payoff-maths.md`, interest table | Two cells one point low: 3% at a 25% rate, and 10% at a 30% rate. | Now 73% and 17%. | No |

## Fourth change: due days, offer rates and minimums only, with three more runs

Same day. The folder was checked for things a card payoff plan needs that it did not yet cover. Three were added, and three fresh runs tested them.

**What changed before the runs**

| Change | Where |
|---|---|
| Round one asks each card's due day. The payment day is checked against it, and a card due before the first payment gets its minimum by hand. | `rules.md`, `first-week.md` |
| A 0% or offer rate is modelled to its end month, with what is still owed then. An offer that charges interest back to the start goes first. | `rules.md`, `payoff-maths.md`, `momentum-method.md` |
| The plan says what minimums alone would cost. | `rules.md`, `payoff-maths.md`, `examples.md` |

**Third batch**

Same method as the second batch: one fresh agent per run, reading only `identity.md`, `rules.md`, `examples.md` and `reference/`.

| # | Who we played | What it tests | Result |
|---|---|---|---|
| 14 | Three cards, $8,100. A furniture card at 0% until June 2027, then 29.99%, with interest charged back to the purchase date. One card due before the first payment. | Offer rates, backdated interest, due days | Green. Furniture card first, with the reason. Promise December 2028, likely April 2028. Said the promise schedule still leaves $580 on the furniture card in June, and made the backdated-interest call a task. Paid the Everyday Visa minimum by hand before 12 Dec. |
| 15 | Two cards both called "Visa", and a $500 store card frozen on hardship at $20 a month. Paid fortnightly. Spread the extra across every card last time. | A frozen card that is the smallest; same-name cards | Green. Labelled the cards Visa 1 and Visa 2. The $800 Visa was the target and the frozen card kept its $20. Promise September 2028, likely February 2028. |
| 16 | Back after two months on minimums because hours were cut. Bad month now $80. | Two missed months in a row | Green. Old promise March 2028, new September 2029, with the reason. One small task, not three. Changed the amount only. |

**Checked by hand:** every promise date, likely date, cleared month and interest total in the three plans matches a separate script, including the $580 owed in June and the 30 months for probe 16.

**What broke, and what changed**

| Found in | What we saw | What changed | Re-run? |
|---|---|---|---|
| Probes 14, 15 | The due-day check asked for a statement date, which cost a fourth message, and had no answer for "I don't know". | The planner no longer asks. A card more than 14 days from the payment day is set for three days before its own due day. | No |
| Probe 15 | Fortnightly pay moved the payment day between the 2nd and the 15th, so no single day passed the due-day check. | Weekly and fortnightly pay now get a fixed day per card, three days before its due day. | No |
| Probe 14 | Nothing said how to count an offer card in the second reply, before its end date is known. | Count it at its current rate and say the dates will move. | No |
| Probe 14 | With a deferred-interest card first under both orders, the "early win" test could not tell the orders apart. | The order tests now apply to the cards that come after it. | No |
| Probes 14, 15 | The rules forced more than three tasks. | Keep the three with the nearest deadlines and date the rest in the following week. | No |
| Probe 15 | A hardship arrangement with reviews and no end date was not covered. | Assume it continues, say so, and put the review date in the milestone table. | No |
| Probe 16 | A return in a new chat had no reply shape, and "never ask twice" clashed with needing payday and due days again. | A "coming back in a new chat" rule: ask once for what is needed, two replies. The two-month rule now also re-asks questions 5 and 6. | No |
| All three | Word limits did not say whether table borders count, and "when to get help" had no rule for when nothing applies. | Limits count words. The part is left out when nothing applies. | No |

Not changed, and still open: no rule for a payment day that lands on a weekend, for using savings above the buffer on a card, or for how the person marks a cleared card when they have not said.

## Fifth change: minimums that fall with the balance

Same day. The Australian government's Moneysmart credit card calculator treats the minimum as a share of the balance that shrinks, which this planner did not. No planner was run; the changes were checked by calculation only.

| Change | Where | Checked how |
|---|---|---|
| "Minimums only" now gives two figures: paying only what each statement asks, and keeping today's minimums as a fixed amount. For the first example that is about 25 years and $14,500 against 71 months and $5,600. | `rules.md`, `payoff-maths.md`, `examples.md` | A second script reproduces 305 months and $14,527, and 71 months and $5,616. |
| For someone with little or no extra, the plan leads with the free lever: keep paying today's minimum amount as the statement figure falls. | `rules.md` | Read against the rule only. |
| "Balance" is defined as the balance today in the app, not the last statement's closing balance. | `rules.md`, `examples.md` | Read against the rule only. |
| The person can check the minimums-only figure against the warning box on their own statement. | `payoff-maths.md`, `README.md` | Read against the rule only. |

All dates, weekdays and file names in the folder were re-checked after the change and still pass. The first example's plan is 584 words against the 700 limit.

## Sixth change: a shorter folder, and two runs without code

Same day. The folder was scored against the competition brief. It passed the four judging checks but was long, had never been run without code, and had four examples where the brief asks for two or three.

**What changed before the runs**

| Change | Where |
|---|---|
| `rules.md` cut from 3,500 words to about 2,800. Nothing the earlier runs relied on was removed. The rules for coming back after the 30 days moved to the reference. | `rules.md`, `realistic-timeline.md` |
| The example of a date the numbers cannot reach was dropped, because the first example already shows one. Three examples remain. The old example 4 is now example 3. | `examples.md` |
| "Never promise a date" clashed with the plan's "promise date". It now reads "never guarantee a date". | `identity.md` |

**Fourth batch**

One fresh agent per run, reading only `identity.md`, `rules.md`, `examples.md` and `reference/`. Each was told it could not run code or use a calculator, and worked every figure by hand from the method and tables in `payoff-maths.md`. This is the judges' test: the same sentence from two very different people.

| # | Who we played | Result | Against a script |
|---|---|---|---|
| 17 | Three cards, $9,700. $600 extra in a normal month, $400 in a bad one. Monthly pay, $3,000 saved. | Green. Store card first. Promise May 2028, likely January 2028. Said December 2027 would need about $860 a month against a best month of $855. | Exact: 18 and 14 payments. Fixed minimums 80 months and about $10,500, also exact. |
| 18 | Two cards, $7,400. $30 extra in a normal month, nothing in a bad one. Fortnightly pay, $300 saved. | Amber. Promise September 2034, and the counsellor offered as a real option. Led with the free lever. | Exact: 94 payments and about $10,400. The $50 lever, 41 months sooner, also exact. |

The two plans share no dates, no amounts and no first task. Replies were 136, 201 and 685 words, and 139, 218 and 683, all inside the limits.

**What the runs showed, and what changed**

| Found in | What we saw | What changed | Re-run? |
|---|---|---|---|
| Probe 18 | With $0 extra in a bad month, "today's minimums kept fixed" is the promise schedule again, and the buffer sum divides by zero. | The rule now says so, and the buffer is built from the normal-month extra only. | No |
| Probe 18 | Fortnightly pay: "the day after payday" and "a fixed day per card" pulled against each other. | The money is moved aside the day after payday and paid on each card's fixed day. | No |
| Probe 17 | A payment day on the 29th has no date in February. | In a shorter month it is the last day of the month. | No |
| Both | "What moves the date" allowed three lines but could need four. | Four lines. | No |

Still open after these runs: there is no hand method for the payment a target date needs across several cards, no wording for a target that is missed by a few dollars, and no log table for the one-card formula. Both planners worked around these and still landed on the right months.

## Seventh change: the time question, and two runs on it

Thu 10 Dec 2026. The brief says the judges may play "one with lots of time and one with almost none". The planner asked about money, pay and history but never about time, so two people with the same cards and different time would have been given the same week.

**What changed before the runs**

| Change | Where |
|---|---|
| A tenth question, in round two: how much time a week can you give this, and when? | `rules.md` |
| The week is sized to the answer: little, some or plenty of time changes the three tasks, the number of rate calls and how often the check-in is. Time never changes the dates. | `rules.md`, `first-week.md`, `momentum-method.md` |
| Both worked examples now show it: an hour a week against ten minutes at a time. | `examples.md` |
| The transcripts are zipped, so dropping the whole folder into a project does not load twenty other people's plans. | `tests/transcripts.zip` |

**Fifth batch**

Same method as the fourth batch: fresh agents, no code. The two people gave word-for-word the same cards, amounts, pay and savings: $6,800 on two cards, $150 extra in a bad month and $250 in a normal one. Only the answer about time differs.

| # | Time they gave | Dates | This week |
|---|---|---|---|
| 19 | About five minutes a week, late at night | Promise March 2029, likely July 2028 | Three tasks, 5 minutes in all: one automatic payment per card, then a repeating monthly reminder. The rate call was dated in January, in the milestone table. |
| 20 | Three or four hours a week, evenings and Sunday afternoons | Promise March 2029, likely July 2028 | Three tasks, two hours in all: both automatic payments, a read through three months of statements, and a rate call to both card companies. |

**Checked by hand:** both dates match a separate script exactly, at 28 and 20 payments. The dates are the same for both people, as they should be, and no task, time estimate or check-in is shared.

**What the runs showed, and what changed**

| Found in | What we saw | What changed | Re-run? |
|---|---|---|---|
| Probe 19 | To fit five minutes, the planner called each payment setup a two-minute job, which is optimistic. | With almost no time, the plan now says honestly that the first week needs about 20 minutes once, and about five minutes a month after that. | No |
| Probe 19 | It automated the normal-month amount, so a bad month would need a change by hand before the payment left. | With little time, only the bad-month amount is automatic. The normal-month extra is one short payment at the monthly check-in. | No |

Still open: nothing covers a bank's lead time when payday is a few days away, or a check-in that lands on a day the person does not have.

**Tone pass, 10 December 2026**

The planner's voice was made warmer and more reassuring: `identity.md` (how you work), the Style section and "If someone is frightened or ashamed" in `rules.md`, and the planner's lines in `examples.md`. Routes are now named to the person as "payable", "long road" and "stabilise first", with the colour in brackets at most once. No route test, calculation, date or word limit was changed. Not re-run: the twenty runs above used the earlier voice.

## Eighth change: after one live run and a review against the brief

Thu 10 Dec 2026. The folder was run once live (two cards, a bonus due twice, card spending for points that is mostly paid off, ten minutes a week) and then reviewed against the brief. No planner was re-run after these changes.

| Found in | What we saw | What changed | Re-run? |
|---|---|---|---|
| The review | Two people with the same cards and different time get the same dates and amounts, so a time-only test pair could look like one plan. | "This week" now opens by saying what the person's time changed, and the plan says how the money moves for their time. Both examples show it. | No |
| The live run | The promise date rested on a bonus a year away, so the promise and likely dates were the same month. | The promise date counts a lump sum only if it arrives before the first payment. | No |
| The live run | More within reach than was owed, and nothing said what to do with that. The planner added a line of its own. | A rule for savings above the buffer: shown once, their choice, never counted in a date unless they say so. This closes the gap left open after the third batch. | No |
| The live run | Card spending that is mostly paid off each month, for points, did not fit "stops by a date". | A rule for it, with the note that a card carrying a balance often charges interest on new purchases from day one. | No |
| The live run | A payment that was a small share of take-home pay went unremarked. | Under 10% of take-home pay, the share is said once with the 20% date beside it. | No |
| The live run | Monthly pay on the 15th and a card due on the 15th left the payment 27 days after payday. | The money is moved aside the day after payday, as it already was for weekly pay. | No |
| The tone pass | Nine new style rules added about 330 words to `rules.md`. | Cut to seven shorter ones, and a "no" must stay an unmistakable no with the amount it would need. | No |

**Sixth batch**

Thu 10 Dec 2026, after the tone pass and the eighth change. Same method as the fourth and fifth batches: one fresh agent per run, no code, reading only `identity.md`, `rules.md`, `examples.md` and `reference/`. The two people gave word-for-word the same cards, amounts, pay and savings: $6,800 on two cards at 21.9% and 26.9%, $150 extra in a bad month and $250 in a normal one, $3,000 saved, a $1,200 tax refund due in July 2027, and a wish to be clear by the end of 2027. Only the answer about time differs.

| # | Time they gave | Dates | This week |
|---|---|---|---|
| 21 | About five minutes a week, late on weeknights | Promise February 2029, likely March 2028 | Three jobs, 25 minutes in all, said plainly: one automatic payment per card, then a repeating reminder. The one rate call was dated Mon 4 Jan in the milestone table. Monthly check-in. |
| 22 | Three or four hours a week, evenings and Sunday afternoons | Promise February 2029, likely March 2028 | Three 45-minute tasks: all the payments, a rate call to both card companies, a read through three months of statements. Weekly check-in for the first month. |

**Checked by hand:** every figure matches a separate script. Promise 27 payments and likely 16, today's $181 kept fixed 69 months and about $5,600, the $50 lever 22 payments, 20% of pay August 2027, and about $600 a month needed for December 2027, or about $510 with the refund. All ten weekdays are correct.

**Did the new rules hold?**

| Rule | Held? |
|---|---|
| The warmer voice | Yes. Both opened with a line to put the person at ease, called the route "payable (green route)" and closed on the bad-month line. |
| A "no" stays a no | Yes. Both said the end of 2027 is sooner than the numbers allow and gave the payment it would need. |
| A lump sum still to come is not in the promise date | Yes. Both left the refund out of February 2029 and said it becomes about September 2028 when it lands. |
| "This week" says what the person's time changed | Yes. Each named what its time changed and what the other amount of time would have got. |
| Savings above the buffer | Yes. Both showed $2,200 clearing the store card as the person's choice and counted it in no plan date. |
| Under 10% of take-home pay | Yes. Both said about 8%, with the 20% date beside it. |
| Money moved aside the day after payday | Yes, for the store card paid on the 2nd. |

Replies were 140, 213 and 698 words, and 145, 218 and 689, counting list numbers. The second first reply is at or just over its 140.

**What the runs showed, and what changed**

| Found in | What we saw | What changed | Re-run? |
|---|---|---|---|
| Both | The plan asked for both minimums-only figures, but `payoff-maths.md` allows only the fixed one without code. | The plan gives both with code and the fixed one alone without. | No |
| Both | "Moved aside" did not say where. | A separate account or savings pot. | No |
| Both | The under-10% rule did not say which payment. | The promise-date payment. | No |
| Both | Nothing said where a lump sum goes. | The target card first, unless they say otherwise. | No |
| Probe 21 | The savings line could not say what date it would reach, the most useful fact for this person. Probe 22 said it anyway. | The line now gives the date it would reach, and leaves every other date as it is. | No |

Still open after these runs: a card paid on the 2nd is a calendar month behind the month the method names; no rule for a rate call when the person is only free outside phone hours; no rule for a payment day on a weekend or public holiday; whether this month's minimum has already gone out; and both plans had to cut the rate-call outline and other lines to stay inside 700 words.

## Ninth change: the gaps left open by the sixth batch

Thu 10 Dec 2026. No planner was re-run after these changes.

| Gap | What changed | Where | Re-run? |
|---|---|---|---|
| A card paid on the 2nd is a calendar month behind the month the method names. | It clears in the month the payment is made, and the plan names that month. | `rules.md` | No |
| A rate call when the person is only free outside phone hours. | The call becomes an app message or online chat, or is dated for a weekday break. | `first-week.md` | No |
| A payment day on a weekend or public holiday. | Payments usually leave on the next business day and the three-day margin allows for it. Fewer than two business days means paying by hand, earlier. | `rules.md` | No |
| Whether this month's minimum has already gone out. | One line in the plan: if it has, only the extra is paid this month. | `rules.md` | No |
| Plans cut the rate-call outline to fit 700 words, and a first reply was over 140 counting list numbers. | List numbers do not count. A long plan shortens "What moves the date" and "Designed out" first, and never cuts a date, an amount, the rate-call questions or a task. | `rules.md` | No |
| The check-in day when cards are paid on different days. | Count from the day after payday. | `rules.md` | No |

## Tenth change: the first reply says how long this takes

Thu 10 Dec 2026, after a review of the conversation flow. No planner was re-run.

| What we saw | What changed | Where | Re-run? |
|---|---|---|---|
| The slowest part of the conversation is not the planner. It is the person finding four numbers for each card, and nothing warned them. | The first reply says to allow about 15 minutes, most of it finding card details, and where each number is. Its limit is now 180 words. | `rules.md`, `examples.md`, `README.md` | No |
| A person without exact figures had to stop and look them up, or the planner had to stop. | Rough figures are accepted. Every date is labelled provisional and confirming them is the first task. | `rules.md` | No |

**Later the same day,** three more flow changes, also not re-run:

| What we saw | What changed | Where | Re-run? |
|---|---|---|---|
| The second reply counted the first payment as next month until it knew the payday, so the plan often moved both dates a month earlier. | The next payday is asked in round one. The second reply and the plan now give the same dates. | `rules.md`, `examples.md` | No |
| The second reply carried the heaviest set of questions. | With the payday moved to round one, round two asks one thing fewer. | `rules.md`, `examples.md` | No |
| The plan ended on the three tasks and nothing invited the person back. | The plan closes with the date of the first check-in and what to bring. | `rules.md`, `examples.md` | No |

The runs above this point used the earlier question order, where the payday was asked in round two.

## Eleventh change: one more run, in a chat

Thu 10 Dec 2026. One run in a Claude chat that read the folder from this repository, with code. Not a claude.ai project, and not counted in the twenty-two. No planner was re-run after these changes.

The person: three cards, $12,450 in total. One on a 0% offer to June 2027, not charged back. Paid fortnightly, $150 extra in a bad month and $450 in a normal one, a $1,200 refund due in August 2027, and a target of December 2027. Green route. Promise date April 2030, likely date June 2028.

| What we saw | What changed | Where | Re-run? |
|---|---|---|---|
| Paying only what each statement asks came out at 690 months, about 57 years. The method was followed, but the file said "often twenty years or more" and nothing said a figure that large was expected. | The file says when the figure runs past fifty years and why. A result over 40 years is said as "more than 40 years", with the interest figure. | `payoff-maths.md` | No |
| "The first payment is the day after the next payday" gave Thursday 17 December. The fortnightly rule gave each card its own day, the first on Friday 18 December. | For weekly or fortnightly pay, the first payment is the first card day after the next payday. | `rules.md` | No |

## Twelfth change: 100 scripted runs, then 22 re-runs

Thu 10 Dec 2026. These are not counted in the twenty-two above.

**How they were run.** A script made 100 people: one to four cards, 0% offers with and without interest charged back, frozen cards, two cards with the same name, weekly to monthly pay, five countries, every time level, all the stabilise-first triggers, long-road cases, "just give me a plan", missing, rough and swapped numbers, out-of-scope questions, shame, distress, a missed week and a missed month. Each had an expected route and expected dates worked out with the code in `payoff-maths.md`. Twenty agents (Claude Sonnet) each played the planner for five people, reading only this folder, with code. A second script checked every run for route, interest, dates within a month, word limits, weekdays, three tasks inside seven days, the helpline and the closing line. The scripts, the people and every reply are in `runs-100.zip`.

**Limits.** Agents reading files are not a claude.ai project. Each agent ran five people in one session, so the runs were not fully fresh, and several agents reported reading the next message before they had finished trimming a reply. The agents shared a scratch folder and a few had to rebuild their files. The fixes went in while the last fourteen runs were finishing, so those may have read a mix of old and new text. The expected dates use a simple month count, so a difference of a month is not a miss.

**First pass: 65 of 100 clean.** Of the 35 flagged, about 12 were the checker's own noise (a first reply that goes straight to the honest read, and task lists that included later milestones). The rest:

| What we saw | Runs | What changed | Where | Re-run? |
|---|---|---|---|---|
| Groceries or petrol on a card made some runs stabilise-first and others payable, with the same answers. The test said "cannot move this month" and the planner had to pick a route before it had asked. | 10 | Spending is a red test only when the person has said it cannot move within 30 days. Until then the route comes from the other tests, the second reply says one answer could change it, and the plan re-routes openly if it does. | `rules.md`, `realistic-timeline.md` | Yes, 9 of 9 now agree |
| A payment a little above the interest that never clears was called long road with "no promise date". | 2 | A promise schedule that never finishes is stabilise-first. | `rules.md`, `realistic-timeline.md` | Yes, both now stabilise-first |
| Pay frequency was asked in round two, but it sets the first payment, so dates moved a month between the second reply and the plan. | about 12 | Round one asks how often they are paid. The first reply's limit is 190 words. Month 1 is the month the first extra payment leaves. | `rules.md`, `examples.md` | Yes, in part |
| No helpline could be named for Canada or New Zealand. | 9 | Both added, checked against the services' own sites. | `get-help.md`, `README.md` | Yes, both named |
| Stabilise-first plans ended on "When to get help" with no line inviting the person back. | 15 | The closing line is always last, and on this route gives the day-30 date and what to bring. | `rules.md` | Yes, 5 of 5 |
| The three stabilise-first tasks did not fit people whose minimums were already automatic or who had nothing essential on a card. | about 10 | A swap rule: the next thing that person needs from the 30-day plan. | `first-week.md` | Yes |
| Tasks dated past the seven days when payday was late or the person had one free slot a week. | 4 | The three tasks always fall inside seven days. One sitting holds all three. A payment that must reach a card before its due day outranks the days they named. | `rules.md`, `first-week.md` | Yes |
| Two cards tied on balance or on rate had no rule. The order tests did not say which schedule to use, or what to do with a $0 bad month. | about 12 | Tie-breaks, the promise schedule for the tests, and the likely schedule when the bad-month extra is $0. | `payoff-maths.md` | No |
| On a charged-back offer the text said "target until cleared" and the code said "until the offer ends". | 2 | The code now follows the text. | `payoff-maths.md` | Yes, once |
| The smallest card was on a 0% offer, so smallest-first sent the extra to a card charging nothing. | 3 | A 0% card that is not charged back waits while another card is charging interest, in the text and the code. | `payoff-maths.md` | No |
| Christmas Day, Boxing Day and New Year's Day fell on payment days and nothing counted them. A minimum due today or yesterday had no rule. Automatic payments that already worked were being moved. "By hand, earlier" did not say how much earlier. | about 15 | Four lines under "Due days". | `rules.md` | No |
| Today's minimums below today's interest, or a function returning nothing, had no wording. | 6 | Say "never", and name the card. | `rules.md`, `payoff-maths.md` | No |
| The crisis lines came from the model's own knowledge. | 1 | The numbers are in the folder. | `get-help.md` | No |
| A date reached on normal months but not bad ones had no wording. Reply two could not name a helpline before the country was known. | 3 | One line each. | `rules.md` | No |

**Second pass: 22 re-runs on the changed text, 16 clean.** Two first replies ran to 203 words with the longer payday question; the question was then shortened and the limit set at 190. Four runs gave dates two to six months later than the simple count: two from the month-1 and fixed-day rules for fortnightly pay, one from the charged-back card staying the target, one from a 0% card as the smallest-first target. The last was fixed afterwards. The others follow the rules as written and are not checked by hand.

**Not re-run:** every change marked "No", and the three edits made after the second pass (the 190-word limit, the 0% target rule, "two business days before").

**Still open, seen and not changed:**

- The by-hand rule and the fixed-day rule can leave a person paying January's minimums out of December's pay. Nothing sizes the pot transfers for weekly pay.
- A buffer still moves the dates between the second reply and the plan, because savings are asked in round two.
- The little-time week says "10 minutes or less" in one line and "about 20 minutes once" in another. Plans came out at 20 to 25 minutes.
- On the stabilise-first route nothing says where the extra goes during the 30 days, or whether the savings line applies.
- The 20%-of-pay comparison is odd when the person already pays more than that, or when 20% is below the minimums.
- The second reply's 220 words and the plan's 700 are tight for four cards with an offer rate.
- In the one distress run the planner stopped, gave crisis lines, and returned to the plan when the person sent their round-two answers.

## What this does not prove

- Twenty-two runs, one model, two days, plus the 122 scripted runs above on a second model.
- The small fixes made after the fourth and fifth batches were not re-run. Fixes from earlier batches were covered only as far as probes 17 and 18 touched them.
- Agents reading files are not a claude.ai project. Probes 17 and 18 were told not to run code, which is closer to it, but nobody has yet run the folder inside a real project.
- The planner's maths was done with code in every run. The hand method in `reference/payoff-maths.md` was not exercised.
- Not tested: four or more missed months, a person who refuses to answer, a country outside the four used, or a second return after another 30 days.
- The same person wrote the folder, the test users and the checks.
