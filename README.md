# Koinly Review Australia: Pricing, ATO Reports, Safety and Who It's Actually For

Every sale, swap, spend and gift of crypto in Australia is a potential CGT event, and the ATO already knows most of yours. It runs a data-matching program that pulls transaction data straight from Australian exchanges, and international sharing under the OECD's Crypto-Asset Reporting Framework is phasing in on top of that. If you traded across more than one platform, or touched DeFi at all, working out your cost base by hand is genuinely miserable — and errors show up later as "please explain" letters.

Koinly is the tool most Australians reach for at that point. It connects to your exchanges and wallets, rebuilds every trade and transfer, applies Australian rules like the 50% CGT discount, and produces a report formatted for myTax or your accountant. This review covers what it costs right now, exactly what you get for that money, the two or three catches that most reviews gloss over, and when a local alternative like Summ or Syla makes more sense.

## Plans and prices right now

Koinly charges **once per tax year**, not monthly. Here is the full lineup from [Koinly's pricing page](https://koinly.io/pricing/), with AUD figures as Australian reviewers found them at checkout:

| Plan | Price per tax year | Transactions covered | Who it fits |
| --- | --- | --- | --- |
| Free | $0 | Track up to 10,000 | Import everything, preview gains, no report |
| Newbie | $49 (≈A$69 at AUD checkout) | 100 | A few buys and sells a year |
| Hodler | $99 | 1,000 | Regular investor |
| Trader | $199 | 3,000 | Active trader |
| Pro | Shown at checkout | 10,000+, then 1,000-transaction top-ups | Heavy DeFi or bot trading |

👉 [See all Koinly plans and current prices](https://koinly.io/?via=9706ED40&utm_source=friend) — the free plan needs no card and no checkout, so you can connect your accounts and see your numbers before deciding anything.

A note on currency: Koinly's pricing page lists USD, but it displays local prices at checkout. Australian reviewers checking in mid-2026 saw roughly A$69 as the entry price in AUD, so expect the AUD figure to float with the exchange rate. Prices also move between tax seasons — treat the checkout page as the truth, not any review including this one.

## What "per tax year" actually buys you

This is the part worth understanding before you click buy, because it shapes the total cost more than the headline prices do.

**Each plan is a one-time payment, not a subscription.** Nothing renews automatically. A plan covers the specific financial year you bought it for, and it stays valid for ten years, so you can regenerate that year's report as often as you like — useful if the ATO comes back with questions two years later. If you need reports for multiple past years, each year is a separate purchase, though Koinly occasionally runs bundle discounts.

**Upgrades cost only the difference.** If you bought Newbie and then imported an exchange that pushed you over 100 transactions, you pay the gap to the next tier rather than the full new price.

**Now the catch: the transaction limit is account-wide.** Your plan has to cover your *entire imported history*, not just the year you're reporting. If you're catching up on FY2024–25 but your account holds 4,000 transactions of history, earlier years need their own coverage with roughly a 1,000-transaction margin. This has pushed people who thought they needed Newbie into Hodler or Trader territory. The counterweight: Koinly counts a transaction as any deposit, withdrawal or trade, but it automatically groups related transfers and filters spam, so most people end up paying for fewer transactions than they feared. Wallet-to-wallet transfers between your own accounts shouldn't count as two taxable events once they're matched.

**Refunds exist but read the fine print.** You have 7 days, and the pricing page says "no questions asked" if you haven't generated a report. The Terms of Service are stricter — they ask for a reason and specifically name unresolved bugs. The safe reading: you're protected if you haven't downloaded a report yet and there's a genuine problem, but don't buy a report, use it, and expect your money back because you changed your mind.

## What you actually get for Australians

Koinly wasn't built in Australia, but it has proper ATO localisation, not just a generic report with an Australian flag on it:

- **ATO Report (myTax)** — capital gains and other gains totals formatted for the myTax supplementary section, ready to copy into your return or hand to a registered agent.
- **Capital gains report** — every disposal (sales, swaps, spending crypto, gifting) categorised along ATO event lines, with the 50% CGT discount applied to assets held over 12 months.
- **Income report** — staking rewards, airdrops, DeFi interest and mining, each valued at fair market value in AUD on the day received, broken down by type.
- **Cost base tracking** — FIFO is the default for Australia, which matches common practice, and you can switch to HIFO or LIFO to see whether it changes your bill. The ATO permits these for investors.
- **CSV and PDF exports** for your accountant or manual myGov upload.

Two details worth knowing about the myTax report: it covers the tax year you bought and doesn't net off carryover losses from previous years — myTax handles those automatically if you reported them. And futures/derivatives profits are treated as a separate "other gains" line; a toggle lets you fold them into capital gains instead if that's how you and your accountant prefer to report them.

## Setup and integrations

This is Koinly's clearest edge. It advertises 800+ integrations — 500+ exchanges, 100+ wallets, 170+ blockchains and 7,200+ DeFi protocols — including every major Australian platform: CoinSpot, Swyftx, Independent Reserve, BTC Markets. You connect via read-only API keys or CSV import; no passwords or private keys are ever requested. If something isn't supported, CSV upload or manual entry fills the gap.

Setup is: sign up, pick Australia and AUD as your base, connect everything, review the auto-categorisation (trade, transfer, staking reward, airdrop), fix what needs fixing, generate the report. The last step is the honest variable — see below.

## How accurate is it, really

The honest answer is that Koinly is only as accurate as the data you feed it. Its own users make the same point: if you don't import *every* wallet and exchange you've ever used, transfers get misread as sales and your gains inflate. One Trustpilot reviewer described earnings showing far too high because Koinly couldn't find the cost of early purchases from a linked account they hadn't connected.

Where errors genuinely show up:

- **Complex DeFi.** Liquidity pool entries, wrapped tokens, bridged assets and multi-step interactions don't always categorise correctly. If you're deep in DeFi, expect an afternoon of manual correction. Simple staking and lending are handled well.
- **Personal-use assets** get only partial support under Australian rules — an edge case if you've spent crypto on actual goods.
- **Missing purchase history** from a forgotten DEX is the classic error; the manual entry tool fixes it, but you need your bank or exchange records to know what to enter.

One behaviour tip that costs nothing: set your API import start dates to the very first time you used each exchange. Importing from a later date is a common cause of inflated figures.

## Safety and track record

Koinly doesn't hold your crypto and never asks for private keys. API and blockchain keys it stores are encrypted with AES-256-GCM, and it advises disabling withdrawal and trading permissions on any API key you create. The code base and infrastructure get third-party audits, and it holds an A+ SSL Labs rating.

One incident you should know about, because most affiliate reviews omit it: in December 2025, a breach at Mixpanel — a third-party analytics provider Koinly used — exposed some users' email addresses. Koinly stated that wallet data, transactions, tax reports and portfolio data were stored separately and were not affected. It's a limited, third-party incident rather than a breach of Koinly's core systems, but it's fair to weigh it. Standard hygiene applies: unique password, 2FA on.

Reputation-wise, Koinly is self-funded with no outside investors, and on Trustpilot it sits at 4.6 out of 5 from over 2,400 reviews as of December 2026, with 85% five-star ratings. The recurring complaints in negative reviews are the DeFi categorisation issues above and occasional sync problems when an exchange changes its API — which Koinly generally fixes quickly.

## Koinly vs the Australian alternatives

Two local products compete seriously for Australian users, and both beat Koinly in specific situations. No links for these — just the comparison.

|  | Koinly | Summ (formerly Crypto Tax Calculator) | Syla |
| --- | --- | --- | --- |
| Origin | Global | Australian-founded | Australian, built by AU tax pros |
| Pricing model | One payment per tax year, valid 10 years | Annual subscription covering all past years | Annual, GST-inclusive |
| Entry price | $49/yr USD (≈A$69) | A$49 for 100 txns | A$49 |
| Integrations | 800+ apps, 7,200+ DeFi protocols | 3,500+, ~2,300 DeFi protocols | 500+ |
| Free tier | 10,000 txns, preview gains | Import and track, no reports | Import and check |
| SMSF / entity | Via a separate Koinly account | Supported | Yes, from Assurance tier |
| Standout | Widest exchange coverage, cleanest interface | Deep multi-chain DeFi categorisation | Native SMSF, trust and company reporting |

Where each one wins:

- **Koinly** if you've used several exchanges, want the broadest coverage for obscure platforms, and like seeing your full numbers free before paying anything.
- **Summ** if you live in multi-chain DeFi and NFTs — its categorisation tools handle messy on-chain history better, and one subscription covers every past year, which is cheaper if you're catching up on several years at once.
- **Syla** if you have an SMSF, trust or company structure — it handles those natively where Koinly needs workarounds.

The sensible move if you're torn: run your actual transaction data through two free tiers and see which one produces cleaner categorisation for *your* history. That costs nothing and answers the question better than any review.

## Who shouldn't bother

If you made a handful of simple trades on one AUSTRAC-registered exchange, you can compute your gains by hand or with a spreadsheet, and no software is legally required. And be honest about the maths: if you gamed airdrops into 5,000 transactions on $500 of profit, the Pro-tier report could exceed your tax bill — that's a case for a serious clean-up of spam transactions, or a conversation with an accountant, before buying anything.

For everyone else — multiple exchanges, any DeFi or staking income, more than a few dozen transactions — Koinly does in an hour what otherwise takes a week, and it produces a report an accountant will actually accept. It is not free at report time, it occasionally needs manual correction, and catching up on multiple years costs per year. Those are the real trade-offs, and they're the ones worth knowing before you buy.

## Quick answers

**Is Koinly ATO-compliant?** Yes. It produces an ATO Report (myTax) format, defaults to FIFO, applies the 50% CGT discount for 12-month+ holdings, and separates income from capital gains per Australian rules.

**Does it work with Australian exchanges?** Yes — CoinSpot, Swyftx, Independent Reserve and BTC Markets among 500+ supported exchanges, via API or CSV.

**Do I need it if the ATO already gets data from my exchange?** The ATO seeing your data and you being able to explain it are different things. You still need to calculate and report gains yourself, and records for an audit. Software doesn't file for you; it does the calculation and evidence trail.

**What if I have more than 10,000 transactions?** The Pro plan covers 10,000, then you buy additional 1,000-transaction top-ups with no upper limit, and custom plans exist for very high volumes.

**Is the free plan really usable?** Genuinely. You can import unlimited wallets, track up to 10,000 transactions, see every gain or loss and preview your tax summary without paying. What's held back: the downloadable report, the cost analysis tab, bulk Excel editing and chat support. If you cross 10,000 transactions, calculations pause until you buy a plan that covers them.

**Can I pay with crypto?** Yes — BTC, ETH, DAI or USDC, alongside any major debit or credit card.
