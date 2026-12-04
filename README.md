# StarryDNS Singapore VPS: Which SG1 Plan Do You Need, What Does a Year Actually Cost, and What Can't You Run on It? (Full Plan Table)

StarryDNS's Singapore KVM VPS starts at **$9.87/month** for 1 vCPU, 1GB RAM, 20GB SSD and 1TB of monthly traffic on a 300Mbps port. The Black Friday 1GB box is **$20/year**, with the port cut to 100Mbps. SG1 sits on PCCW, TATA and Singtel transit with a port at SGIX, and that exchange presence is the part of the offer that matters if your users are in Indonesia, Malaysia or Vietnam.

Below are the four standard SG1 plans, the two Black Friday boxes that also cover Singapore, the yearly cost of each, and the account and content rules that decide whether the server is actually usable for your project.

> **Quick picks**
> - Personal blog, bot, DNS resolver, WireGuard endpoint → Black Friday 1GB, $20/year.
> - Docker, a few WordPress sites, a small database → Black Friday 6GB at $50/year (2 cores / 60GB) or standard 3GB at $27.95/month if you need 300Mbps and monthly billing.
> - You want the full 300Mbps port on a 1GB box, or refuse to prepay a year → standard 1GB, $9.87/month.
>
> 👉 [Check current Singapore plan stock and pricing](https://my.starrydns.com/aff.php?aff=1046)

## Singapore plans: standard KVM line

Prices below are USD reference figures converted from the listed HKD amounts, so they move slightly with the exchange rate. The cart defaults to HKD and also accepts USD, CNY, EUR and KRW, and the checkout page is the final word on what you pay.

| Plan | vCPU / RAM / SSD | Traffic & port | Price | Order |
| --- | --- | --- | --- | --- |
| SG-KVM-1GB | 1 / 1GB / 20GB | 1TB · 300Mbps | $9.87/mo | [Order SG-KVM-1GB](https://my.starrydns.com/cart.php?a=add&pid=561&aff=1046) |
| SG-KVM-2GB | 2 / 2GB / 50GB | 1.5TB · 300Mbps | $18.97/mo | [Order SG-KVM-2GB](https://my.starrydns.com/cart.php?a=add&pid=562&aff=1046) |
| SG-KVM-3GB | 2 / 3GB / 100GB | 2TB · 300Mbps | $27.95/mo | [Order SG-KVM-3GB](https://my.starrydns.com/cart.php?a=add&pid=563&aff=1046) |
| SG-KVM-6GB | 4 / 6GB / 200GB | 3TB · 300Mbps | $39.74/mo | [Order SG-KVM-6GB](https://my.starrydns.com/cart.php?a=add&pid=564&aff=1046) |

Two things about that port column. StarryDNS product pages have listed Singapore at 200Mbps while the shopping cart showed 300Mbps; the cart is what provisions the service, but confirm the figure on the order page before paying. And no annual discount is published for the standard line, so treat these as month-to-month prices.

Every plan is KVM with full root access, a custom OS install option in StarryDNS's own control panel, one dedicated IPv4 and a /64 IPv6 block. Provisioning is automatic once your account clears verification, and upgrades can be applied at any time with minimal downtime.

## The $20/year box against the $9.87/month box

Twelve months on the standard 1GB plan costs **$118.44**. The Black Friday 1GB plan costs **$20** for the same twelve months. That is a $98 difference for 1 vCPU, 1GB RAM and 20GB SSD in both cases.

| Black Friday plan | vCPU / RAM / SSD | Traffic & port | Price | Order |
| --- | --- | --- | --- | --- |
| BF 1GB | 1 / 1GB / 20GB | 1TB · 100Mbps | $20/yr with code `LEB2026BF` (was $25/yr) | [Check Black Friday stock](https://my.starrydns.com/aff.php?aff=1046) |
| BF 6GB | 2 / 6GB / 60GB | 3TB · 150–200Mbps | $50/yr, or $5/mo | [Check Black Friday stock](https://my.starrydns.com/aff.php?aff=1046) |

The $98 buys 200Mbps of extra port speed and the right to leave at the end of any month. If you are serving a low-traffic site, a monitoring agent or a VPN endpoint for yourself, neither of those is worth $98 a year, and the $20 plan is the better buy. If you are pushing real bandwidth, or you expect to cancel within a few months, the standard plan's 300Mbps and monthly billing are worth the premium.

The Black Friday nodes run AMD EPYC 7313 processors with 512GB of RAM, four 2TB SSDs in hardware RAID10 and a 1Gbps uplink. The promotion opened on 27 November 2026 across Hong Kong, Osaka, Singapore and Amsterdam, and no end date has been announced. Promotional stock can sell out or be delisted, so check the order page rather than assuming the price will be there next week.

## The two 6GB plans are not the same server

The standard 6GB plan is 4 cores, 6GB RAM and 200GB SSD at $39.74/month, which is **$476.88/year**. The Black Friday 6GB plan is 2 cores, 6GB RAM and 60GB SSD at **$50/year**. The RAM matches; the core count and disk do not.

$50/year is a $50/year server. Reading it as a 90% discount on the $476.88 configuration will leave you short on both CPU and disk the moment you start building containers or hosting more than two or three sites. If 60GB is enough and two cores cover your load, the annual plan is genuinely good value. If you need the 4-core machine, budget for the monthly price.

The 6GB promotional unit's port speed has been quoted as 150Mbps in some places and 200Mbps in others. Provisioned configuration wins; confirm it at checkout.

## What sits behind the SG1 network

StarryDNS buys transit from PCCW, TATA and Singtel and peers at SGIX, the Singapore Internet Exchange. A public looking glass is available, and the published test addresses are `103.200.96.132` (IPv4) and `2403:ad80:a7:7e8::ffff` (IPv6).

Ping and traceroute those from the network your users actually sit on before you order. A Singapore VPS is a latency decision first and a spec decision second, and the test IP tells you more about your specific route than any benchmark table.

## Is Singapore the right StarryDNS location for you?

StarryDNS runs seven locations, and Singapore is one of three Asian sites priced identically for the same specs (Hong Kong, Japan and Singapore). The differences are in transit, port speed and traffic allowance.

| Location | Transit & peering | Port / traffic | Entry price |
| --- | --- | --- | --- |
| Singapore (SG1) | PCCW, TATA, Singtel; SGIX | 300Mbps · 1–3TB | $9.87/mo |
| Hong Kong (HK4) | PCCW, TATA, NTT, Hurricane Electric; HKIX, Equinix | 300Mbps · 1–3TB | $9.87/mo |
| Tokyo (TYO4) | NTT, KDDI, IIJ, Softbank; JPIX | 300Mbps · 1–2.5TB | $9.87/mo |
| Osaka (OSA1) | NTT, KDDI, IIJ, Softbank; BBIX | 300Mbps | $9.87/mo |
| Seoul (SEL1) | Korea Telecom | 100Mbps · 0.5–2TB | $9.87/mo |
| Los Angeles (LA3) | China Telecom, Level 3, GTT; Any2IX | 1Gbps | $7.50/mo |
| Steenbergen (NL1) | GTT, Level3, NTT, Hurricane Electric, Zayo; AMS-IX, NL-IX, DE-CIX | 1Gbps · from 1TB | $4.49/mo |

Singapore is the pick when your users are in Indonesia, Malaysia, Vietnam, Thailand or the Philippines. Hong Kong covers Taiwan, Japan, Korea and Southeast Asia at the same price with more transit providers, and it is the more flexible single location for Asia broadly. Seoul caps the port at 100Mbps and gives you less traffic, so it only makes sense for a Korea-specific audience. Los Angeles is for reaching Asia from a US footprint, not for serving Singapore. The Netherlands is the cheapest line in the catalogue by a wide margin, starting at $4.49/month with a 1Gbps port, and it is the wrong choice if your traffic is in Southeast Asia.

Singapore also has a dedicated server option: Xeon E3-1226v3, 16GB RAM, 1TB HDD, 10TB of traffic at 200Mbps, $99/month. Dedicated servers carry no refund guarantee.

## The terms that decide whether the server fits

These come from the current Terms of Service and Acceptable Use Policy, last revised in December 2020. They are the part of a budget host listing that most reviews skip, and several of them matter more than the spec sheet.

**Refunds.** Three days, no questions asked, first VPS only. After that you can request a pro-rata refund for unused days, minus 10% and any processing fees. If you have burned through your traffic allowance or been suspended for a violation, there is no refund. Dedicated servers are excluded entirely.

**Backups.** None by default. Unless your service explicitly includes backup, you are responsible for keeping a copy off the server. Budget for external storage or a snapshot routine from day one.

**Prohibited use.** Public proxies, public P2P networks, Tor nodes, mining, spam and network scanning are all banned outright. This is the line that rules out a lot of the "cheap VPS for a proxy" use cases people search for. Abuse complaints require a response within 24 hours.

**DDoS.** A targeted IP gets null-routed for 24 hours. That is a blunt mitigation, and it means an attack takes your service offline for a full day rather than degrading it.

**Availability.** 99% SLA. That works out to roughly seven hours of permitted downtime a month, which is a realistic figure for this price bracket but not a promise of five nines.

**Verification.** New orders go through automatic and manual review. You must sign up from a home network, only one account per customer is allowed, and risk scoring may trigger a request for ID documents. The server is provisioned after confirmation and payment checks. Expect a wait measured in hours, not seconds, on a first order.

**Fair use.** You cannot sit at sustained full CPU or full bandwidth unless your plan includes dedicated resources. A 1GB box running a constant 100% load will get attention.

**Billing and cancellation.** Invoices go out 10 days before the due date; overdue accounts are suspended. A chargeback results in immediate suspension and may be recorded in FraudRecord. Cancellation can be immediate (effective 23:00 Hong Kong time the same day) or at the end of the term, and cancelled data is deleted without recovery, with the IP returned to the public pool.

## Who shouldn't buy this

Managed hosting is not on the menu. If you want cPanel, a one-click WordPress installer and someone else handling updates, this is the wrong product.

Automatic backups are not included, so anyone running the only copy of a database on the box should look elsewhere or budget for external backup storage.

Public proxies and Tor relays are explicitly banned. The $20/year plan is a fine personal VPN endpoint, but reselling proxy access will get the account closed.

Anyone optimising purely for RAM per dollar will find better ratios. StarryDNS's pitch is Asian network quality at a mid-budget price, not the cheapest spec sheet, and community write-ups of the Japan locations say the same thing: stable uptime, good latency, not the best value per gigabyte.

If your users are in North America or Europe, the Netherlands and Los Angeles lines are cheaper and better placed than Singapore.

## FAQ

**Is Singapore or Hong Kong better for Southeast Asia?**
Singapore. It is the region's main interconnection point and the SG1 transit mix is built for it. Hong Kong is the stronger choice if you also need Taiwan, Japan and Korea, and it costs the same for identical specs.

**Can the $20/year plan run WordPress?**
Yes, for a single low-traffic site. 1GB of RAM with 20GB of SSD handles WordPress and MariaDB comfortably at small scale; add a page cache before you add traffic. Two or three sites with plugins and a WooCommerce install will want the 6GB tier.

**Will the price go up when I renew?**
StarryDNS does not publish an annual discount for the standard line, so those plans are month-to-month at the listed rate. The Black Friday prices are annual prepay offers, and renewal pricing is set by the invoice you receive. Check it before you commit to a multi-year plan.

**Do I need to pass verification before the server comes online?**
Yes. New accounts are reviewed manually as well as automatically, and the review can ask for identification. Sign up from a residential connection and use one account only.

## Pick by workload, then check two things at checkout

One core and 1GB for a blog, a bot or a personal endpoint: the Black Friday 1GB at $20/year. You give up 200Mbps of port speed and prepay twelve months, and you save $98 against the monthly plan.

Multiple containers, a few sites or a small database: the Black Friday 6GB at $50/year if 2 cores and 60GB fit, otherwise the standard 3GB at $27.95/month, which gets you 300Mbps, 2TB of traffic and no annual lock-in.

You want the full port speed on the smallest box, or you might cancel in three months: the standard 1GB at $9.87/month, where the three-day refund window applies to your first VPS.

Before you pay, confirm two things on the order page: that the promotional plan is still in stock, and what port speed the cart actually assigns to your plan. Both have shifted between the product pages and the checkout in the past.

👉 [Start with the Singapore plan list and current stock](https://my.starrydns.com/aff.php?aff=1046)
