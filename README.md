# BuyVM ID Verification: Do you have to send a passport, what triggers a check, and what happens if you refuse? (Signup rules, full plan prices, refund windows)

BuyVM's terms ask for a legitimate first name, surname and home address, require the order to be placed from your own residential internet connection, and require account details that match your payment method. The ID document comes later: the terms let BuyVM hold funds and demand identity documents or proof of source of funds after an automated risk flag or once you pass a usage limit. Nothing in the terms describes an upload step during normal signup. That reading comes from checking BuyVM's terms and public pages in October 2026.

Below is what the signup form actually exposes, which orders get flagged, what a flag costs you in money and data, and who should not buy from BuyVM at all.

> **Most readers want the $3.50/month 1 GB KVM slice**: 20 GB SSD, unmetered bandwidth, about 25% of a physical core. It runs a Tor relay, a small WireGuard endpoint or a backup target without complaint. The 2 GB at $7 only pays off if you genuinely eat that quarter core; the 4 GB at $15 is the first plan with a dedicated core. 👉 [Check the $3.50/month 1 GB slice](https://my.frantech.ca/aff.php?aff=7343)

If having your real name and home address on a hosting account is a dealbreaker, stop reading here. No payment method fixes that, and the rest of this article explains why.

## What BuyVM actually asks for at signup

| What they ask | Required? | What it means in practice |
| --- | --- | --- |
| First name and surname | Yes | Must be a legitimate name, not an alias |
| Address | Yes | Residential address only. P.O. boxes and mail-forwarding addresses are refused |
| Connection used to order | Yes | Must come from your residential ISP. VPN, proxy, Tor or datacenter IPs are ruled out |
| Account details vs payment method | Yes | The name on the account has to match the card, PayPal or crypto account paying for it |
| Email address | Yes | Needed to open the account and receive tickets |
| Phone number | No | Not requested |
| Passport, utility bill, selfie | Only after a flag | The terms allow a demand for ID or proof of source of funds after a risk flag or above a usage limit. There is no described upload flow at registration |

The phone number exemption is real and saves you one data point. The other six rows are the ones that matter: name, address, connection type and payment match together mean the account is tied to a real person from the first minute, whether or not a document ever changes hands.

One review site grades BuyVM at the top of its KYC scale and states that ID is required from every customer. Its own quoted terms are the same sentence everyone quotes, which requires accurate identification and contact details, not a scanned document. Treat "ID on risk flag" as the accurate description and "ID for everyone" as a stricter reading of the same text.

## Full plan list and current prices

KVM slices and block storage slabs, all unmetered on bandwidth, all managed through BuyVM's in-house Stallion panel. Prices are USD.

| Plan | RAM / storage / CPU | Price | Order |
| --- | --- | --- | --- |
| Slice 512 MB | 512 MB / 10 GB SSD / ~15% of a core | $24/year (from $2.00/mo) | [512 MB annual](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1 GB | 1 GB / 20 GB SSD / ~25% of a core | $3.50/mo | [1 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2 GB | 2 GB / 40 GB SSD / ~50% of a core | $7.00/mo | [2 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 4 GB | 4 GB / 80 GB SSD / dedicated core | $15.00/mo | [4 GB with dedicated core](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 8 GB | 8 GB / 160 GB SSD / 2 vCPU | $30.00/mo | [8 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 12 GB | 12 GB / 240 GB SSD / 3 vCPU | $45.00/mo | [12 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 16 GB | 16 GB / 320 GB SSD / 4 vCPU | $60.00/mo | [16 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 20 GB | 20 GB / 400 GB SSD / 5 vCPU | $75.00/mo | [20 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 24 GB | 24 GB / 480 GB SSD / 6 vCPU | $90.00/mo | [24 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 28 GB | 28 GB / 560 GB SSD / 7 vCPU | $105.00/mo | [28 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Block storage 250 GB | 250 GB slab / 1 GB RAM / 1 core | $7.00/mo | [250 GB block storage](https://my.frantech.ca/aff.php?aff=7343) |
| Block storage 500 GB | 500 GB slab / 2 GB RAM / 2 cores | $15.00/mo | [500 GB block storage](https://my.frantech.ca/aff.php?aff=7343) |
| Block storage 1000 GB | 1000 GB slab / 4 GB RAM / 4 cores | $30.00/mo | [1000 GB block storage](https://my.frantech.ca/aff.php?aff=7343) |
| Block storage 2000 GB | 2000 GB slab / 2 GB RAM / 4 cores | $60.00/mo | [2000 GB block storage](https://my.frantech.ca/aff.php?aff=7343) |
| Block storage 3000 GB | 3000 GB slab / 12 GB RAM / 8 cores | $90.00/mo | [3000 GB block storage](https://my.frantech.ca/aff.php?aff=7343) |
| Block storage 4000 GB | 4000 GB slab / 16 GB RAM / 8 cores | $120.00/mo | [4000 GB block storage](https://my.frantech.ca/aff.php?aff=7343) |

Two details the plan table hides. The 2000 GB slab ships with less RAM than the 1000 GB one, so large storage buyers should read the memory column, not just the disk number. And backups are a paid add-on at 10% of the instance price, or $0.50/month on the 512 MB and 1 GB slices.

DDoS protection is not bundled. A filtered IP costs **$3/month per protected IP**, which changes the math against hosts that include it.

## What triggers an ID check

Most flags come from one of these four:

1. **Ordering over a VPN, proxy, Tor or a datacenter IP.** The terms say registration and orders must come from your residential connection, so a masked IP is a rule violation on its own.
2. **A name or address that doesn't match the payment instrument.** A card issued to J. Smith paying for an account registered to M. Jones is the classic fraud signature.
3. **A P.O. box or mail-forwarding address.** Refused outright.
4. **A billing address that doesn't exist or doesn't match the IP location.** Early user reports from a 2018 Reddit thread describe BuyVM as unusually strict here, claiming ID and utility bill requests followed mismatches. That predates the January 2025 acquisition by Cloudzy AI and describes the old regime, so treat it as history rather than current procedure.

Usage is the other lever. The terms reserve the right to ask for identity documents or proof of source of funds above a usage limit, which in practice means a sudden traffic spike or payment pattern on a cheap slice can put the account under review.

## What happens after a flag

Your funds can be held while the request is outstanding. You either produce the document or source-of-funds explanation, or you leave.

The refund window is short and depends entirely on how you paid. Card and PayPal payments are refundable **within 3 days of the first order payment**, requested through a billing ticket. Cryptocurrency and Alipay payments are **not refundable at all**. If you pay in crypto to avoid a paper trail, you also give up the exit.

Cancelling destroys the server and every backup attached to it, with no recovery path. A cancellation filed at renewal takes effect on the next due date, not immediately. BuyVM can also suspend or cancel at any time for any reason without notice, and abuse complaints follow a pull-first pattern: the service goes offline, you answer the ticket, and you get 24 hours to fix the problem.

👉 [See current slice prices before you commit](https://my.frantech.ca/aff.php?aff=7343) — at $3.50/month the risk is small, but that three-day refund clock starts at the first payment, not at the moment you notice a problem.

## Crypto payment does not decouple you from your name

Accepted methods are credit and debit cards, a verified PayPal account, cryptocurrency through CoinPayments, and Alipay. Monero is not on the list.

Because account details must match the payment method, a crypto payment still sits inside an account registered to your legal name and home address. Crypto removes the card trail, not the identity. Anyone choosing BuyVM expecting crypto to function as an anonymity layer is buying the wrong product.

## Tor is allowed, anonymity is not

BuyVM explicitly permits Tor exit, relay and bridge nodes, which most budget hosts refuse. One review source adds I2P to that list. Content rules follow the law of the country where the server sits, and staff state they will not touch a service without asking through support first. Personal data goes to law enforcement only under a court order, and there is no published no-logs policy.

There is no official .onion address, and the residential-ISP rule means you cannot register over Tor in the first place. The permission is for operators who are fine being identified.

## Company, locations and stock

BuyVM has run since 2010 as part of Frantech Solutions and was acquired by Cloudzy AI in January 2025. The site still carries both names: the About page describes BuyVM as part of Frantech Solutions, the contact page lists joint management with Cloudzy AI Information Technology L.L.C. and a Dubai office. Jurisdiction write-ups disagree between Canada and the UAE, so don't rely on either for a legal argument.

The KVM slices sales page lists Las Vegas, New York and Luxembourg. Network documentation also lists Miami. When checked in October 2026 that sales page carried an out-of-stock notice pointing buyers toward sister company Cloudzy, so confirm availability before you plan a deployment around one location.

## If you will not hand a host your real name and address

Two alternatives show up repeatedly in this conversation. Both sets of facts below come from the vendors' own comparison pages and have not been independently audited.

**Packetra** is operated by ASPB Limited in Hong Kong and launched in January 2026. Signup needs an email address and password, with no ID, phone number or postal address. It runs its own BTCPay Server for Bitcoin and Monero. Plans start at €9.90/month in Finland and €13.90/month in Switzerland for 1.5 GB RAM, 25 GB disk and unmetered 1 Gbit/s, with DDoS protection included on IPv4. Tor exit nodes are not allowed, and there is no money-back guarantee on VPS plans.

**OnionVPS** advertises zero KYC, crypto-only billing across 20+ coins including Monero through OxaPay, entry pricing at $4/month, 138 locations and DDoS scrubbing included.

BuyVM beats both on price at every matched tier and is the only one of the three that permits Tor exit traffic. It also has sixteen years of operating history behind it. What it will not give you is an account that isn't tied to your legal identity.

## FAQ

**Does BuyVM require ID to sign up?**
Not as a documented step. The terms require accurate identification details, a real name and a residential address, and reserve the right to demand identity documents or proof of source of funds after a risk flag or above a usage limit.

**Can I sign up with a VPN?**
No. Registration and orders must originate from your residential ISP connection, which rules out VPNs, proxies, Tor and datacenter IPs.

**Is Monero accepted?**
No. Crypto runs through CoinPayments and Monero is not among the listed options.

**What happens if I refuse to send ID after being flagged?**
Funds can be held while the request stands. Card and PayPal refunds close three days after the first payment. Crypto and Alipay payments are non-refundable, and cancelling wipes the server and its backups.

**Can I run a Tor exit node?**
Yes. Exit, relay and bridge nodes are explicitly allowed under the acceptable use policy.

**How long do refunds take?**
Card and PayPal refunds can be requested within 3 days of the initial order payment via a billing ticket. There is no refund path for crypto or Alipay.

## Which plan, and what to check before you order

Running a Tor relay or exit and comfortable with your name on the account: the **$3.50/month 1 GB slice** covers a relay comfortably, and the annual 512 MB at $24 is enough for a bridge. Pushing serious exit traffic: the **8 GB at $30** with 2 vCPU and 160 GB SSD. Storing bulk data rather than serving it: a block storage slab, but compare RAM across tiers because the 2000 GB slab has less memory than the 1000 GB one.

Unwilling to give a real name and home address: BuyVM is not the host for you, and no amount of crypto at checkout changes that.

Three things to confirm before paying. Order from your home connection with the VPN off. Type the name exactly as it appears on your card or PayPal account. Use a residential street address, spelled the way your bank has it, and skip the PO box entirely.

👉 [Start with the $3.50/month 1 GB KVM slice](https://my.frantech.ca/aff.php?aff=7343)
