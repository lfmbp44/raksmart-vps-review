# RAKsmart Review: Is the $3.24 VPS Enough, What Happens When a China IP Gets Blocked, and Why Its Ratings Run From 2.6 to 5.0 (Plans, Hourly Billing, Backup Reality)

RAKsmart's cheapest public cloud VPS is the Lin1024: one CPU core, 1 GB RAM, 25 GB HDD, 5M "China Optimized VIP" bandwidth, one IPv4 address, Linux only, **$3.24 per month** or $0.0053 per hour. There is no free plan. The VPS page advertises a 30-day money-back guarantee, and a recent third-party review lists a 30-day free trial alongside it.

That is a low entry price from a company that also sells bare metal, managed databases and load balancers. The parts that decide whether it works for you are the parts the marketing pages skip: spinning disks on the cheap tiers, an escalating fee schedule for replacing a blocked IP, and support tickets that sometimes answer with a single line.

## Quick verdict

- **Good fit:** dev and test boxes, small sites where you keep your own backups, short-lived proxy or transit nodes, and anyone who wants hourly billing without a minimum term.
- **Start with:** Lin1024 on HDD at $3.24/mo if disk speed doesn't matter, or the SSD version of the same plan at $3.92/mo if it does.
- **Skip it if:** you need a contractual uptime SLA, you expect the provider to recover your data after a hardware failure, or you're running a China-facing service and can't absorb IP replacement costs.
- **Confirm before paying:** the exact config shown at checkout, and the refund plus IP replacement terms, screenshotted by you.

👉 [See the current RAKsmart VPS price list and hourly rates](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime)

## RAKsmart plans and prices

The public cloud VPS price list I checked runs from the $3.24 Lin1024 up to a 16-core Win/Lin16384 at $30.17 a month, and every row bills hourly as well as monthly. The hourly column is the one that matters for temporary work: a 1 GB box at $0.0053/hr costs about 13 cents a day.

| Plan | CPU / RAM | Disk | Bandwidth | Price | Order |
| --- | --- | --- | --- | --- | --- |
| Lin1024 | 1 core / 1 GB | 25 GB HDD | 5M China VIP | $3.24/mo · $0.0053/hr | [ Order Lin1024 HDD](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Lin1024 SSD | 1 core / 1 GB | 25 GB SSD | 5M China VIP | $3.92/mo · $0.0064/hr | [ Order Lin1024 SSD](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Lin2048 | 2 cores / 2 GB | 40 GB HDD | 10M China VIP | $6.24/mo · $0.0102/hr | [ Order Lin2048 HDD](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Lin2048 SSD | 2 cores / 2 GB | 40 GB SSD | 10M China VIP | $7.28/mo · $0.0119/hr | [ Order Lin2048 SSD](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Win/Lin4096 | 4 cores / 4 GB | 80 GB HDD | 15M China VIP | $10.65/mo · $0.0174/hr | [ Order the 4-core HDD plan](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Win/Lin4096 SSD | 4 cores / 4 GB | 80 GB SSD | 15M China VIP | $12.67/mo · $0.0207/hr | [ Order the 4-core SSD plan](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Win/Lin8192 | 8 cores / 8 GB | 160 GB HDD | 20M China VIP | $19.40/mo · $0.0317/hr | [ Order the 8-core HDD plan](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Win/Lin8192 SSD | 8 cores / 8 GB | 160 GB SSD | 20M China VIP | $23.50/mo · $0.0384/hr | [ Order the 8-core SSD plan](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Win/Lin16384 | 16 cores / 16 GB | 320 GB HDD | 20M China VIP | $30.17/mo · $0.0493/hr | [ Order the 16-core HDD plan](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Win/Lin16384 SSD | 16 cores / 16 GB | 320 GB SSD | 20M China VIP | $38.31/mo · $0.0626/hr | [ Order the 16-core SSD plan](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |

Two things to note. The list continues past the 16-core tier, and the prices above are the ones shown on that price list rather than a region-by-region quote, so the figure you see at checkout for a specific location can differ. The SSD upgrade on the entry plan costs $0.68 a month, which is the best-value line item in the whole table.

## The second price list on the VPS page

RAKsmart's VPS landing page shows a different, smaller set of four tiers with different specs. The entry one is listed at $3.25, one cent above the Lin1024, but with 50 GB HDD and a 1M port instead of 25 GB and 5M China-optimized bandwidth.

| Tier | CPU / RAM | Disk | Bandwidth | Price | Order |
| --- | --- | --- | --- | --- | --- |
| Entry-Level | 1 core / 1 GB | 50 GB HDD | 1M / unlimited | $3.25/mo | [ Order the $3.25 entry tier](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Advanced | 2 cores / 4 GB | 100 GB HDD | 100M / unlimited | $12.40/mo | [ Order the Advanced tier](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Enterprise-Level | 4 cores / 8 GB | 200 GB NVMe | 500M / unlimited | $44.80/mo | [ Order the Enterprise tier](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |
| Professional | 8 cores / 16 GB | 200 GB NVMe | 1G / unlimited | $80.60/mo | [ Order the Professional tier](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime) |

Compare the two entry options before you click buy. The $3.24 plan gives you a 5M China-optimized port and a smaller disk. The $3.25 plan gives you double the disk and a 1M port. For a China-facing node, the $3.24 config is the one you want; for storage-heavy work, the other. The tiers above entry also diverge sharply: $12.40 buys 4 GB of RAM on the VPS page but only 2 GB at $7.28 on the price list. Read the config line, not the price.

## What $3.24 a month actually buys

A 1 GB Linux box with a 5 Mbit port. Saturating that port around the clock moves roughly 1.6 TB in a month, which is far more than most small sites use. One Trustpilot reviewer ran about 480 GB through a VPS in five weeks.

The HDD is the real constraint. Spinning disks hurt MySQL, package installs, container image pulls and anything that touches many small files at once. Paying $3.92 for the SSD version of the same plan removes that problem for less than the price of a coffee.

Some rough rules from the specs:

- **Static site or cached WordPress with a CDN in front:** 1 GB works. Turn on swap anyway.
- **WordPress with a database and a handful of plugins on the same box:** move to Lin2048 at $6.24. The extra gigabyte matters more than the extra core.
- **Docker, build agents, anything with a JVM:** 2 GB minimum. The 1 GB plan will spend its day swapping.
- **Temporary proxy or transit node:** the entry plan is fine, but read the next section first.

👉 [Start with the $3.24 Lin1024 plan](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime)

## Beyond the VPS: what else is on the shelf

The catalog is wider than the price list suggests. Managed PostgreSQL, Redis, MongoDB and MySQL; object storage and block storage; L4 and L7 load-balancing listeners; autoscaling; backups and snapshots; DDoS mitigation with a web control panel and API. Bare metal cloud and dedicated servers sit alongside it, with dedicated specs running from 1 TB HDD to 1 TB SSD and optional cPanel or DirectAdmin licences at extra cost.

Geography is where the numbers get slippery. The company says it can place workloads in 30+ data centers across North America, South America, Europe, Asia, Oceania and Africa. A third-party review counted nine listed VPS locations. An older profile listed six cities: Korea, Japan, Singapore, Portland, San Jose and Los Angeles. Those are three different measurements (total facilities, VPS order locations, and one reviewer's snapshot), and the only one that affects your order is the location dropdown at checkout.

For Asia, the "China Optimized VIP" label on every plan in the first table is the selling point. Users on HostingSeekers describe CN2 routing and faster-than-expected access from mainland China. Treat the routing claims as user reports rather than a published network map.

## The China problem: blocked IPs and escalating replacement fees

This is the item to read twice if you're buying from mainland China or serving users there.

A Trustpilot review dated 26 October 2026 describes a VPS bought on 18 September 2026. On 23 October the IP was blocked by the Great Firewall, and support confirmed the address had been blackholed. The user says total traffic over five weeks was about 480 GB, used to reach ChatGPT, Gemini and Claude and to download files through a proxy.

The replacement fee schedule quoted to that user: **$5 for the first IP change, $10 for the second, $30 for the third, $50 for each one after that.** The same reviewer said the title of the penalty policy was visible in RAKsmart's knowledge base but the page itself would not open, so the terms couldn't be checked after the fact. When they asked for a refund instead, support required a $5 penalty first; the amount was eventually deducted from the account balance and the refund went through.

No hosting provider can promise an IP will never be blocked. What you can control is knowing the fee schedule before you buy, and keeping your own copy of it. If your use case depends on a clean IP for China access, budget for repeat replacement costs or pick a provider whose policy you can read in full at signup.

## Data loss, suspensions and downtime: what users reported

Three more recurring complaints, all single-user statements on Trustpilot, not tests:

- **Hardware failure with no recovery (April 2026).** Two separate reviews, dated 2 and 4 April 2026, describe a VPS hardware failure that wiped all data. Support confirmed recovery wasn't possible. One reviewer says the compensation offered was a one-day service extension. Practical conclusion: keep an external backup. RAKsmart's snapshot feature is not a substitute for a copy you control.
- **Suspension after an abuse report (5 May 2026).** A user says their service was suspended after a malicious report, with template replies and no logs or evidence provided. Whatever happened, the lesson is that abuse handling can be abrupt and the appeals process slow.
- **Daily downtime (27 July 2026).** One reviewer reports 30 minutes to an hour of downtime every day, with tickets answered only by "We're working on it."

Set against that, a March 2026 review calls the VPS cheap with solid configurations, and HostingRanked reviewers describe fast sites, easy free SSL setup, automatic backups and support replies within minutes. One HostingRanked reviewer rates uptime 2/5 and mentions a couple of minor outages; another says renewal pricing was explained upfront with no surprises.

## How to read RAKsmart's ratings

The scores span 2.6 to 5.0, and every sample is tiny. That spread says more about the platforms than about the servers.

- **Trustpilot: 2.6/5 from 7 reviews**, all in the last 12 months. Trustpilot is where people go after a dispute, and the page notes the company hasn't invited reviews recently.
- **HostingRanked: 4.4/5 from 8 reviews**, split into speed 4.4, uptime 4.0, support 4.5, value 4.1. The most balanced sample of the four.
- **HostingAdvice: 4.6/5**, with a page whose content dates to 2023 even though it carries a 2026 review date. Useful for product catalog detail, not for current pricing.
- **iTechGuides: 3.0/5**, ranked "Paid #83 of 143" in cloud hosting. The page discloses that vendors can pay for ranking positions and that paying vendors may get fuller reviews that change their score. Read that disclosure before treating the number as independent.
- **HostingSeekers: 7 reviews, all 5/5**, written in promotional language. The specific details inside them (CN2 routing, hourly billing for temporary nodes, Chinese-language support, tickets answered within about half an hour, a backend that feels basic) are worth noting; the perfect score isn't.

Seven reviews on one platform and seven on another tell you the product is polarizing, not that it is good or bad. Weight HostingRanked's mixed sample highest, then the dated Trustpilot complaints, then the perfect-score sites.

## Renewal pricing, refunds and the trial: what's confirmed

- **Renewal price:** not verified. One HostingRanked reviewer mentions a renewal increase and calls it normal for the industry; another says renewal pricing was clearly explained at purchase. No published renewal rate was available to check, so ask support for the renewal quote in writing before you commit to an annual term.
- **Refunds:** the VPS page advertises a 30-day money-back guarantee, and iTechGuides lists a 30-day free trial. An older HostingAdvice spec table lists the money-back guarantee as "n/a". The Trustpilot case above did end in a refund, after a $5 deduction. Get the current terms from support and keep the reply.
- **Uptime:** RAKsmart's VPS page advertises a 99.9% service uptime guarantee, while a third-party review of the same brand lists 99.999% in one section and 99.9% in another. Neither is an SLA document, so don't buy on the number.

## Who should buy RAKsmart, and who shouldn't

**Buy it for:** a cheap hourly box you'll delete in a week; a small site with traffic you can afford to lose for an hour; a test environment that mirrors a production server; a China-facing node where the 5M optimized port at $3.24 is the actual reason you're here.

**Don't buy it for:** a production database, a store where a hardware failure means lost orders, or anything that needs a support engineer to read logs within minutes. The April 2026 reports are the reason. If your workload can't survive a total disk loss, the price difference between RAKsmart and a provider with replicated storage is cheaper than the outage.

**On the budget-VPS shortlist generally:** compare three things before choosing anyone. Whether the entry tier uses SSD or HDD, whether hourly billing is available, and whether the IP replacement and refund terms are readable before purchase. RAKsmart does well on the first two and poorly on the third, which is exactly the trade-off its price reflects.

## Before you order

Two checks take five minutes and save the arguments later. First, open the checkout page and confirm the config you're actually buying, because the $3.24 and $3.25 entry plans are different machines. Second, screenshot the refund, IP replacement and renewal terms, and ask support to confirm the renewal rate in a ticket you can keep.

If your workload is a throwaway node or a small site with your own backups, the Lin1024 at $3.24 is the cheapest sensible way in, and $3.92 buys you the SSD version.

👉 [Check the $3.24 Lin1024 plan and current hourly pricing](https://billing.raksmart.com/whmcs/aff.php?aff=10736&aff_rtype=affiliateonetime)
