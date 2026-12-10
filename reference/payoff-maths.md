# Payoff maths

Used at step 3. Every date in a plan comes from this file, and so does the choice of which card gets the extra.

## The method

Fix one total monthly payment: every card's minimum today, plus the extra. Keep that total the same every month, even as minimums fall.

Each month, for each card:

1. Add interest: balance x rate / 12.
2. Pay each card its minimum, or its whole balance if that is less.
3. Put everything left of the total on the target card. A frozen card is never the target while another card still has a balance.
4. When a card reaches zero, its payment moves to the next target the same month.

The target is the highest rate (avalanche) or the smallest balance (snowball).

Count the first payment month as month 1. Round up. A plan that says "March" means the last payment is in March.

## If you can run code

Use this. It is the same method.

```python
def payoff(cards, total, order):
    # cards: [{"name": str, "bal": float, "apr": 0.229, "min": float}]
    # a frozen card also has "frozen": True, with "apr": 0 and "min" set to its agreed payment
    # a card on an offer rate also has "promo_end": 4 (the offer covers months 1 to 4)
    #   and "apr_after": 0.262; add "deferred": True if interest is charged back
    # order: "avalanche" or "snowball"
    cs = [dict(c) for c in cards]
    month, interest, cleared, owed = 0, 0.0, [None] * len(cs), [None] * len(cs)
    while any(c["bal"] > 0.005 for c in cs):
        month += 1
        if month > 600:
            return None  # never at this payment
        for c in cs:
            on_offer = "promo_end" in c and month <= c["promo_end"]
            c["rate"] = c["apr"] if on_offer or "promo_end" not in c else c["apr_after"]
            c["first"] = c.get("deferred", False)  # a charged-back offer card stays the target until it is cleared
            if c["bal"] > 0:
                i = c["bal"] * c["rate"] / 12
                c["bal"] += i
                interest += i
        left = total
        for c in cs:
            if c["bal"] > 0:
                p = min(c["min"], c["bal"], left)
                c["bal"] -= p
                left -= p
        live = [c for c in cs if c["bal"] > 0.005]
        # frozen cards go last: they get extra only once every other card is cleared
        # a deferred-interest offer goes first until it is cleared
        if order == "avalanche":
            live.sort(key=lambda c: (c.get("frozen", False), not c["first"], -c["rate"]))
        else:
            # a 0% card waits while another card is charging interest
            live.sort(key=lambda c: (c.get("frozen", False), not c["first"], c["rate"] == 0, c["bal"]))
        for c in live:
            p = min(left, c["bal"])
            c["bal"] -= p
            left -= p
        for k, c in enumerate(cs):
            if c["bal"] <= 0.005 and cleared[k] is None:
                cleared[k] = month
            if c.get("promo_end") == month:
                owed[k] = round(max(c["bal"], 0))
    return month, round(interest), cleared, owed
```

It returns months to finish, total interest, the month each card clears, and what each offer card still owes in the month its offer ends, all in the order the cards were given. Two cards with the same name each keep their own month.

## If you cannot run code

For one card:

months = -ln(1 - r x B / P) / ln(1 + r)

where B is the balance, P the monthly payment and r the rate / 12. If P is not larger than r x B, the answer is never.

For several cards, work in stages:

1. Give each card its minimum, and the target card its minimum plus the extra.
2. Use the one-card formula on every card to find which clears first, and in how many months (n). It is usually the target, but with a small extra another card can clear first on its minimum alone.
3. Move every other card forward n months: new balance = B x (1 + r)^n - P x ((1 + r)^n - 1) / r. For a card at 0%, new balance = B - P x n.
4. Add the cleared card's payment to the target card. If the target was the one that cleared, pick the next target.
5. Repeat until no card is left, and add up the months.

Say the result is approximate, to within a month or two.

## Lookup table: months to clear one card

Payment is a fixed amount, shown as a share of the starting balance. No new spending.

| Monthly payment | 15% rate | 20% rate | 25% rate | 30% rate |
|---|---|---|---|---|
| 2% of balance | 79 | 109 | never | never |
| 2.5% | 56 | 67 | 87 | never |
| 3% | 44 | 50 | 58 | 73 |
| 4% | 31 | 33 | 36 | 40 |
| 5% | 24 | 25 | 27 | 29 |
| 7.5% | 15 | 16 | 16 | 17 |
| 10% | 11 | 12 | 12 | 12 |
| 15% | 8 | 8 | 8 | 8 |
| 20% | 6 | 6 | 6 | 6 |

## Total interest, as a share of the starting balance

| Monthly payment | 15% rate | 20% rate | 25% rate | 30% rate |
|---|---|---|---|---|
| 2.5% of balance | 40% | 66% | 117% | never |
| 3% | 30% | 47% | 73% | 118% |
| 5% | 16% | 23% | 31% | 40% |
| 10% | 8% | 10% | 13% | 17% |

## A worked check

$3,000 at 24%, paying $150 a month (5% of the balance):

- Interest in month 1: $3,000 x 0.24 / 12 = $60. So $90 comes off the balance.
- Months to clear: 26. Total interest: about $870.
- The table says 25 to 27 for 5% at 20% to 25%. It agrees.

If a result disagrees with the table by more than two months, redo it before showing it.

## A buffer first

If the plan builds a buffer, work out the months it takes: the gap divided by the monthly extra, rounded up. In those months every card gets its minimum only. The extra starts on the target card the month after.

## Minimums only

There are two versions. The plan gives both in one line.

**What each statement asks.** A card's minimum is a share of the balance, so it shrinks as the balance shrinks. Take each card's share from its own numbers: today's minimum divided by today's balance. Each month the card gets that share of its balance, and never less than $25 or today's minimum, whichever is smaller. No payment moves from one card to another. Once an offer rate ends, count that card's minimum as at least the month's interest plus 1% of the balance. This is the slow road, often twenty years or more. When a card's minimum share is close to its monthly rate, such as 2% of the balance against a 21% rate, it can run past fifty years. That is the method working, not an error. Say any result over 40 years as "more than 40 years", with the interest figure beside it.

**Today's minimums kept as a fixed amount.** Run the method with the total set to today's minimums and no extra. This asks for nothing more than they pay now, and it is far quicker. For someone with little or no extra, it is the first lever.

```python
def statement_minimums(cards):
    months, interest = 0, 0.0
    for c in cards:
        bal, share, floor, m = c["bal"], c["min"] / c["bal"], min(25, c["min"]), 0
        while bal > 0.005:
            m += 1
            if m > 1200:
                return None
            ended = m > c.get("promo_end", m)
            i = bal * (c["apr_after"] if ended else c["apr"]) / 12
            bal += i
            interest += i
            pay = c["min"] if c.get("frozen") else max(floor, share * bal)
            if ended:  # once an offer ends, the minimum covers the interest and a little more
                pay = max(pay, i + 0.01 * bal)
            bal -= min(pay, bal)
        months = max(months, m)
    return months, round(interest)
```

If either function returns nothing (`None`), that version never clears: say "never".

Say it like this: "Paying only what each statement asks: about 25 years and about $14,500 in interest. Keeping today's $170 every month instead: 71 months and about $5,600." If either one never clears, say "never" for that one.

Without code, give the fixed version only, and say the statement version is longer without putting a number on it.

**A check they can do.** Card statements in Australia and the United States print a minimum repayment warning: how long the balance would take on minimums alone. If the figure on their statement is far from the one here, use theirs and say so.

## A card on an offer rate

For a 0% or low-rate promotion, use the offer rate up to and including the month it ends, and the rate that follows from the next month. Record what is still owed in the end month. That figure goes in the plan, beside the date.

By hand: work the card at the offer rate until the end month, then carry on from that balance at the new rate.

**If interest is charged back to the start** (deferred interest), a balance left at the end date is charged all the interest the offer had held off. This file cannot work that amount out, because it depends on the purchase date and the full rate. So:

- That card is the target until it is cleared, whatever the order would otherwise be. Say why in one line.
- If it still cannot be cleared by the end month, say so, give what will be owed, and make "ask the card company what the backdated interest would be" a task this week.

**If interest is not charged back**, the offer does not change the order. A card at 0% is usually last in line until its offer ends. Book a rate call for the month before the end date.

## A frozen card

For a card on a hardship arrangement with interest stopped, set its rate to 0 and its minimum to the small monthly amount being paid, and mark it frozen. It keeps that amount every month. The extra goes to the other cards first, even when the frozen card has the smallest balance. When every other card is cleared, their payments move to the frozen card. Confirm with the person when the arrangement ends, and put that date in the milestone table. If it has no end date, assume it continues, say so, and put the next review date in the table instead.

## What this leaves out

- Card companies work out interest daily and some minimums include fees. Real statements will differ by small amounts.
- Minimums usually fall as the balance falls. This method keeps the payment fixed, which is faster and is the point. "Minimums only" below shows the difference.
- New spending and fees. Any new spending, annual fee or late fee pushes every date out.

So every date is an estimate. Say that once in the plan.

## Which card gets the extra

Minimums are paid on every card either way. This only decides where the extra goes.

### The two orders

| Order | Extra goes to | What it is good at |
|---|---|---|
| Avalanche | The highest interest rate | Costs the least interest |
| Snowball | The smallest balance | Clears a whole card soonest |

### What the research says

Avalanche is cheaper. That is arithmetic.

But finishing matters more than optimising. A 2012 study in the Journal of Marketing Research analysed records for about 6,000 customers of a debt settlement company. Closing off whole accounts predicted who cleared all their debt, whatever the size of the accounts closed. Its authors recommend telling people both things, the cheapest order and the motivating effect of clearing small balances, so the person can choose.

So the planner always runs both and shows the difference in money and months. No one is moved to the dearer order without seeing its price.

### How to pick

Start with smallest balance first. It matches the research above.

A card at 0% on an offer that is not charged back is not the smallest-first target while another card is charging interest. It gets its minimum until the others are cleared or its offer ends.

Ties: when two cards have the same balance, the higher rate goes first. When two have the same rate, the smaller balance goes first. The same on both: the order the person gave them.

Switch to highest rate first if any of these is true:

- Smallest first costs more than 5% of the total debt in extra interest, or takes more than three months longer. Run this test on the promise schedule. If the bad-month extra is $0, the two orders give the same promise schedule, so run all three tests on the likely schedule instead.
- The person says they want the cheapest route and have not quit a plan before.
- On the promise schedule, smallest first does not clear its first card at least six months sooner than highest rate first would. Then there is no early win to buy.

One case overrides both orders: a card on a deferred-interest offer goes first until it is cleared. See "A card on an offer rate" above. Apply the tests in this section to the cards that come after it.

If both orders pay the same card first, say so and move on.

### How to say it

Give the numbers, then the recommendation, then the choice:

> Highest rate first: done in 42 months, $10,700 interest, first card cleared in month 29.
> Smallest first: done in 43 months, $11,500 interest, first card cleared in month 9.
> You stopped twice before when nothing seemed to move. I'd take the early win for about $800 more. It is your call.

If they choose the other order, use theirs.
