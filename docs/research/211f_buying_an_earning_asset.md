# 211f. Buying an earning asset

Date: 2026-12-01. Queue 155, deep dive 211, lane f.
Labels: MEASURED (counted or read directly on a public page or filing in this session), STATED (claimed by a marketplace, platform, or third party), UNKNOWN, INFERENCE (my reasoning).

What is already covered in prior pages and not repeated here: Empire Flippers public feed counts by model, Motion Invest's 87-listing snapshot ($131 median monthly income), Flippa's 50-listing new-site snapshot, Acquire.com's 3.9x SaaS multiple, and FTC done-for-you store cases are in `docs/research/210g_what_small_online_businesses_actually_sold_for.md`. TrustMRR's payment-verified medians ($237 Stripe all-time) and Chrome Web Store user distribution (64.22% under 100 users) are in `docs/research/209g_verified_small_automated_businesses.md`. Domain flipping on GoDaddy Auctions and Afternic is in `docs/research/209d_resale_and_arbitrage_of_goods.md`. This page focuses on buying an existing earning digital asset, marketplace mechanics, platform transfer rules, measured post-purchase outcomes and fraud, public due diligence limits, and a zero-dollar paper test.

## Bottom line

- Buying a small earning asset skips the cold-start problem, but it does not fit a few-hundred-dollar budget for anything vetted: verified software, plugins, and newsletters usually start at $5,000 to $50,000, while sub-$5,000 listings on open marketplaces are largely unvetted and exposed to fabricated traffic or revenue (STATED and INFERENCE).
- Measured post-purchase evidence is harsh: in Empire Flippers' own buyer studies, 36% of content sites declined within 6 to 24 months even in 2019 (before Google's 2023 to 2026 search updates) and 65% of non-content, non-FBA digital assets (SaaS, apps, KDP, subscriptions) saw ROI decline ([Empire Flippers content ROI study](https://empireflippers.com/content-sites-roi/); [Empire Flippers digital assets ROI study](https://empireflippers.com/digital-assets-roi-study/)). Publicly traded acquirer Onfolio Holdings recorded over $3.06 million in goodwill impairments in 2023 plus $561,000 in intangible asset write-downs across 2024 and 2025 on acquired websites and online businesses ([Onfolio 2023 Form 10-K](https://www.sec.gov/Archives/edgar/data/1825452/000165495424004048/R10.htm); [Onfolio 2025 Form 10-K](https://www.sec.gov/Archives/edgar/data/1825452/000165495426003083/R15.htm)) (MEASURED).
- Platform transfer rules eliminate several asset classes outright: Google AdSense and Amazon Associates forbid transferring accounts, Instagram and TikTok forbid selling or transferring accounts (with 46% to 48% measured block rates on advertised accounts), and Shopify requires prior written consent to transfer an app ([YouTube AdSense help](https://support.google.com/youtube/answer/9914702); [Amazon Associates Operating Agreement](https://affiliate-program.amazon.com/help/operating/agreement); [PlayerSells block-rate study](https://playersells.com/learn/bought-an-account-and-it-got-suspended-what-actually-happened); [Shopify Partner Program Agreement](https://www.shopify.com/partners/terms)) (MEASURED).
- Assets with clean official transfer mechanisms and code an agent can audit are Chrome extensions, WordPress plugins (under 10,000 installs), mobile apps (App Store and Google Play), newsletters (Substack and Beehiiv), and standalone micro-SaaS (MEASURED).
- Best path forward is a zero-dollar, 90-day paper test: track 20 real public listings (Chrome extensions, small WordPress plugins, and payment-verified micro-SaaS) without buying, log public due diligence scores at day 0, and measure 90-day survival and public usage changes before committing any owner capital (INFERENCE).

## Marketplaces: prices, multiples, verification, and fees

All multiples below are converted to monthly profit (or monthly revenue where noted, since some marketplaces price on revenue) so they can be compared directly.

| Marketplace | Main assets | Low-end price range | Usual multiple (monthly profit unless noted) | Income verification | Buyer and seller fees |
|---|---|---|---|---|---|
| Flippa | Websites, SaaS, apps, extensions, newsletters, YouTube, stores | Under $500 to $50M+ (STATED, [Flippa pricing](https://flippa.com/pricing)) | About 17x to 32x monthly profit on $10K to $100K deals (1.43x to 2.62x annual profit by model in H1 2026; STATED, see `docs/research/210g_what_small_online_businesses_actually_sold_for.md`) | Expert vetting team reviews stated financials of every asset priced above $50,000 ("Vetted by Flippa"); optional partner integrations include Shopify, Stripe, WooCommerce, QuickBooks, Google Analytics, AdMob, and AdSense (MEASURED, [Flippa trust and verifications](https://flippa.com/product/trust-and-verifications/)) | Buyers: $0 Free or $49/mo ($490/yr) Premium; $5 card hold to bid ($500 hold at $5,000+); buyer pays Escrow.com (3.25% up to $5K, $10 min, with 20% Flippa discount) or FlippaPay (from 0.5% to 1% at $5K+). Sellers: $29 to $599 listing + 10% success fee under $500K (MEASURED, [Flippa pricing](https://flippa.com/pricing); [Flippa escrow help](https://support.flippa.com/hc/en-us/articles/360000774276-Pricing-Escrow-Fees-FlippaPay-Fees-and-Buyer-Verification)) |
| Acquire.com | Micro-SaaS, apps, newsletters, ecommerce | Mostly $10,000+ (STATED, `docs/research/210g_what_small_online_businesses_actually_sold_for.md`) | Median 46.8x monthly profit (3.9x annual profit in 2024 and 2025; STATED, see `docs/research/210g_what_small_online_businesses_actually_sold_for.md`) | Buyer FAQ does not claim an independent financial audit; exact verification scope UNKNOWN | Buyers: Free to browse public summaries; $390/yr Premium (up to $250K TTM) or $780/yr Platinum to contact founders; Acquire pays Escrow.com fees. Sellers: $25 to $100/mo + 8% closing fee under $250K, 7% to $1M, 6% above $1M (MEASURED, [Acquire Buyer FAQs](https://help.acquire.com/buyer-faqs-1); STATED, [ZeroRaised comparison](https://zeroraised.com/blog/where-to-sell-a-saas-business)) |
| Motion Invest | Content sites, tool sites, YouTube channels | Under $1,000 (starter sites) to $500,000; earning median $131/mo (MEASURED, `docs/research/210g_what_small_online_businesses_actually_sold_for.md`) | Median 28.6x monthly revenue on live earning listings (MEASURED, `docs/research/210g_what_small_online_businesses_actually_sold_for.md`; sites under $100K listed on gross revenue rather than net profit, MEASURED, [Motion Invest sell page](https://www.motioninvest.com/sell-site/)) | Terms state Motion Invest may review listings and request verification, but place due diligence responsibility on the buyer (MEASURED, [Motion Invest Terms](https://www.motioninvest.com/terms-of-service)) | Buyers: fees disclosed during transaction; exact buyer fee schedule not published on Terms page (UNKNOWN). Sellers: $0 listing fee, tiered success commission depending on sale size (exact tiers not published on [Motion Invest sell page](https://www.motioninvest.com/sell-site/)) |
| Empire Flippers | Content, FBA, SaaS, KDP, YouTube, digital products | Floor is $2,000/mo net profit (12+ months history), so asks usually start around $50,000+ (STATED, `docs/research/210g_what_small_online_businesses_actually_sold_for.md`) | Typical 26.4x monthly profit (2.2x annual profit; STATED, `docs/research/210g_what_small_online_businesses_actually_sold_for.md`) | Broker vets 12+ months of financials and traffic before listing (STATED, `docs/research/210g_what_small_online_businesses_actually_sold_for.md`) | Buyers: $0 commission (STATED). Sellers: $10,000 minimum commission up to $66,666.66 (STATED, [ZeroRaised comparison](https://zeroraised.com/blog/where-to-sell-a-saas-business)) |
| Microns.io | Profitable micro-SaaS, apps, newsletters, directories | $1,000 to $1,000,000 ask; requires 5+ months old and paying customers (MEASURED, [Microns pricing](https://www.microns.io/pricing)) | UNKNOWN (no sold-multiple dataset published on pricing page) | Team vets listings and verifies buyers before seller contact; exact audit depth not published (MEASURED, [Microns pricing](https://www.microns.io/pricing)) | Buyers: $0 free (5-day deal delay) or $40/mo ($299/yr) Premium, non-refundable; 0% buyer commission. Sellers: $0 listing fee; 10% from $1K, 8% from $10K, 6% from $100K (MEASURED, [Microns pricing](https://www.microns.io/pricing)) |
| Tiny Acquisitions | Micro side projects and small sites | Site BLOCKED by robots.txt when fetched; Indiemaker also reported the domain unreachable on November 17, 2026 (MEASURED, [Indiemaker check](https://indiemaker.com/compare-platforms/tiny-acquisitions-alternatives)) | UNKNOWN | UNKNOWN (cannot verify live site) | UNKNOWN (cannot verify live site) |
| SideProjectors | Side projects, early SaaS, scripts, extensions, blogs | UNKNOWN (many pre-revenue side projects; no price floor stated on FAQ) | UNKNOWN (no sold-multiple dataset published on FAQ) | Light submission review only; no financial or traffic audit, no escrow described on FAQ (MEASURED, [SideProjectors FAQ](https://www.sideprojectors.com/faq)) | Buyers: Free to browse. Sellers: Basic submission free ("Zero fees & completely free" in footer; premium features unpriced on FAQ) (MEASURED, [SideProjectors FAQ](https://www.sideprojectors.com/faq)) |
| LetterTrader (formerly Duuce) | Email newsletters only | UNKNOWN (not disclosed on public homepage) | UNKNOWN (not disclosed on public homepage) | Claims "Seller Verified" assets and escrow, but verification steps are not published on the public homepage (MEASURED, [LetterTrader](https://lettertrader.com/)) | Public fee schedule not disclosed on homepage (MEASURED, [LetterTrader](https://lettertrader.com/)) |
| FlipWP | WordPress and WooCommerce plugins, themes, WP SaaS | 10 live listings on homepage ranged from $18,900 to $650,000 (MEASURED, [FlipWP](https://flipwp.co/)) | 18x to 30x monthly revenue (1.5x to 2.5x annual revenue; STATED, [FlipWP valuation guide](https://flipwp.co/inside-the-valuation-sale/)) | Talks through numbers with sellers and adds commentary; no formal third-party financial audit stated (MEASURED, [FlipWP FAQ](https://flipwp.co/faq/)) | Buyers: $299/yr membership for full details and seller contact. Sellers: $99 listing (to $20K), $199 (to $100K), $499 ($100K+) plus 1% success fee above $20K (MEASURED, [FlipWP FAQ](https://flipwp.co/faq/)) |
| ExtensionHub | Chrome and browser extensions | Observed listings from $50 (5 users) to $100,000 (400,000 users) (STATED, [Annex investigation](https://secureannex.com/blog/buying-browser-extensions/)) | UNKNOWN (many listings are pre-revenue and priced per user) | None observed; Annex bought a listed extension directly by email with no platform escrow or verification (STATED, [Annex investigation](https://secureannex.com/blog/buying-browser-extensions/)) | UNKNOWN (direct negotiation off-platform observed by [Annex investigation](https://secureannex.com/blog/buying-browser-extensions/)) |
| TrustMRR | Payment-verified micro-SaaS and AI tools | Any size with connected revenue; median all-time Stripe revenue is $237 (MEASURED, `docs/research/209g_verified_small_automated_businesses.md`) | 16.8x monthly annualized revenue average acquired multiple over last 365 days (1.4x annualized revenue; STATED, [ZeroRaised comparison](https://zeroraised.com/blog/where-to-sell-a-saas-business)) | Revenue read directly from connected payment provider (Stripe, RevenueCat, Polar, etc.), with up to 30% discrepancy possible on refunds/trials (MEASURED, `docs/research/209g_verified_small_automated_businesses.md`) | Buyers and sellers split 3% total (1.5% each) plus Escrow.com fee; sellers pay $29, $199, or $499 for-sale listing plans (STATED, [ZeroRaised comparison](https://zeroraised.com/blog/where-to-sell-a-saas-business)) |

## Underlying platform transfer rules

Whether a purchase can legally and cleanly move into the owner's account depends on the underlying platform, not the marketplace.

- Chrome Web Store: Item transfer to another registered developer account is allowed through Google's Chrome Web Store support form (requires a $5 one-time developer registration fee; transfer keeps the same extension ID, ratings, reviews, and auto-update channel, and took about 7 days in a documented test) ([Chrome Web Store registration docs](https://developer.chrome.com/docs/webstore/register); [Annex investigation](https://secureannex.com/blog/buying-browser-extensions/)). Under Limited Use policy, user data may be transferred in a merger, acquisition, or sale of assets only "after obtaining explicit prior consent from the user" ([Chrome Web Store Program Policies](https://developer.chrome.com/docs/webstore/program-policies/policies)) (MEASURED).
- Apple App Store: Official app transfer is supported in App Store Connect when you have sold an app. The app stays live and retains its Bundle ID, ratings, and reviews; however, historical sales and payment records stay with the seller, promo codes can no longer be generated, and Sign in with Apple, Apple Pay merchant IDs, push certificates, and keychain sharing require technical migration ([Apple App Store Connect transfer overview](https://developer.apple.com/help/app-store-connect/transfer-an-app/overview-of-app-transfer/)) (MEASURED).
- Google Play: Official app transfer is supported via Play Console form between two active developer accounts ($25 one-time registration fee), requiring both accounts' registration transaction IDs. Users, ratings, reviews, and subscriptions transfer, while prior orders, earnings reports, test groups, and linked services (Firebase, AdMob, Google Analytics) do not transfer automatically and must be relinked ([Google Play app transfer help](https://support.google.com/googleplay/android-developer/answer/6230247)) (MEASURED).
- WordPress.org Plugin Directory: Plugins with under 10,000 active users can be transferred self-serve by adding the buyer as a committer, updating readme.txt, and using the Transfer Your Plugin tool. Plugins with over 10,000 users (or beta/featured) require manual review by plugins@wordpress.org from the current owner's email ([WordPress Plugin Handbook](https://developer.wordpress.org/plugins/wordpress-org/transferring-your-plugin-to-a-new-owner/)) (MEASURED).
- Shopify App Store: Shopify Partner Program Agreement section 9.7 explicitly prohibits assignment or transfer without Shopify's prior written consent in its sole discretion, stating that "Transfer can include acquisition, merger, change of control, or other forms of transfer" ([Shopify Partner Program Agreement](https://www.shopify.com/partners/terms)). Developers report Partner Support can migrate an app internally if approved, but there is no guaranteed self-serve transfer (MEASURED and STATED).
- Google AdSense and AdSense for YouTube: Account ownership transfer is explicitly prohibited: "The AdSense Terms and Conditions or AdSense for YouTube Terms of Service don't permit transfers of account ownership" ([YouTube AdSense help](https://support.google.com/youtube/answer/9914702)). A buyer of a website or YouTube channel must apply with or link their own single AdSense account (and a YouTube channel's linked AdSense account can only be changed once every 32 days). Approval of the purchased site on the buyer's AdSense account is not guaranteed (MEASURED).
- YouTube channels: YouTube's Brand Account structure allows transferring channel ownership while AdSense itself does not move with the channel ([YouTube AdSense help](https://support.google.com/youtube/answer/9914702)) (MEASURED).
- Newsletters (Substack and Beehiiv): Both platforms provide official publication ownership transfers. Substack has a built-in Transfer ownership flow in Publication Settings (both parties confirm; recipient link expires in 6 hours; full control of subscribers and billing transfers) ([Substack ownership transfer help](https://support.substack.com/hc/en-us/articles/46921770696340-How-do-I-transfer-ownership-of-my-publication-to-a-new-email-address)). Beehiiv transfers publications between workspaces through Support after email confirmation from both owners and settlement of pending payouts ([Beehiiv ownership transfer help](https://www.beehiiv.com/support/article/31434899303447-transferring-ownership-of-a-publication-or-workspace)) (MEASURED).
- Amazon Associates: Section 12 of the Operating Agreement explicitly prohibits transfer: "You may not assign this Agreement, by operation of law or otherwise, without our express prior written approval" ([Amazon Associates Operating Agreement](https://affiliate-program.amazon.com/help/operating/agreement)). A buyer must replace all affiliate tags with their own approved Associates account (MEASURED).
- Amazon KDP: Amazon policy prohibits holding a second KDP account and explicitly states "We cannot move specific books from one account to another" ([Amazon KDP account management help](https://kdp.amazon.com/en_US/help/topic/G200634350)). Only a full account merge (closing the secondary account) is supported, and sales reports, tax details, active ads, and A+ Content do not transfer (MEASURED).
- Social media accounts (Instagram, TikTok, X): Instagram's Terms of Use explicitly forbid selling, licensing, purchasing, or transferring any aspect of an account or username; TikTok's Terms of Service forbid transferring an account without permission; X's Authenticity policy and Handle Transfer Agreement forbid buying, selling, or transferring accounts or handles ([PlayerSells block-rate study](https://playersells.com/learn/bought-an-account-and-it-got-suspended-what-actually-happened)) (MEASURED).

## Post-purchase outcomes, decay rates, and fraud

Brokers advertise gross sales volume and asking multiples, not buyer returns. The measured and public-filing evidence on what happens after purchase points to high decay, frequent write-downs, and significant manipulation at the low end.

- Empire Flippers Content Sites ROI study (Q4 2019, pre-HCU): Out of 272 eligible buyers who owned a content site for 6 to 24 months, Empire Flippers interviewed 30 by phone. Fourteen (47%) grew monthly net income, 11 (36%) declined, and 5 (17%) stayed flat. Of the 11 declining sites, 63% focused only on content and backlinks or did nothing after purchase, and 54% cited Google updates ([Empire Flippers content ROI study](https://empireflippers.com/content-sites-roi/)) (MEASURED, small self-selected interview sample of 30 out of 272, and stale relative to 2023 to 2026 search changes).
- Empire Flippers Lesser-Known Digital Assets ROI study (Q1 2020): Out of 142 eligible buyers of non-content, non-FBA assets (SaaS, apps, KDP, Merch, dropshipping, subscriptions, digital products, lead gen) held 6 to 24 months, 23 responded. Sixty-five percent saw ROI decline, 21% maintained ROI, and only 14% increased ROI; 39% declined both before and after the pandemic ([Empire Flippers digital assets ROI study](https://empireflippers.com/digital-assets-roi-study/)) (MEASURED, small sample of 23 out of 142, 2020 data).
- Onfolio Holdings (NASDAQ: ONFO) SEC filings: Onfolio is a publicly traded company formed specifically to acquire and operate small profitable internet businesses (content sites, WordPress plugins/services, courses, SEO services). In its 2023 Form 10-K, Onfolio recorded $3,062,579 in goodwill impairment losses across BCP Media ($2,061,763), BWPS ($580,284), and SEO Butler ($420,532) due to lower-than-expected cash flows ([Onfolio 2023 Form 10-K](https://www.sec.gov/Archives/edgar/data/1825452/000165495424004048/R10.htm)). In its 2025 Form 10-K (filed March 31, 2026), Onfolio recorded a further $121,000 intangible impairment in 2024 (Vital Reaction domain) and $439,964 in 2025 ($217,322 on All Things Dogs website domains and $222,642 on DDS Rank) ([Onfolio 2025 Form 10-K](https://www.sec.gov/Archives/edgar/data/1825452/000165495426003083/R15.htm)) (MEASURED). If a full-time professional acquirer repeatedly writes down acquired online businesses, a solo newcomer faces at least as much decay risk (INFERENCE).
- Longitudinal search-traffic decay after Google updates: In a late-2026 dataset of 20,056 websites averaging at least 1,000 monthly Google visits in mid-2023, 1,172 sites (5.8%) lost at least half their estimated Google traffic during the September 2023 Helpful Content Update window. By August to October 2026, only 221 (18.9%) had recovered to 80% of prior traffic; 81.1% had not recovered, and 375 (32.0%) were below 10% of prior traffic. In the March 2024 core update cohort, only 20.1% of 1,011 halved sites recovered ([PageSpeed Matters HCU recovery study](https://www.pagespeedmatters.com/resources/data-studies/helpful-content-update-recovery)) (MEASURED, estimated search traffic).
- Follow-up on Motion Invest listings (2020 to 2023): An independent tracker checked a batch of 20+ Motion Invest listings ($2K to $50K+) in July 2025. Exact survival totals were not published, but multiple named sites were dead, parked, or abandoned: VaporVanity.com disappeared after December 2024, GarageStorageLab.com (listed at 39x monthly income) went offline about 6 months after listing and expired, ArchitectBoy.com died, Elpasony.com was parked, and GuidingBeauty.com and TheShoeBuddy.com were abandoned ([Saulenas Motion Invest follow-up](https://blog.saulenas.com/p/website-investments-roi)) (STATED, qualitative follow-up).
- Traffic-fabrication economics on Flippa: In November 2021, International Persuasion Machines probed 418 Flippa listings with 154,625 automated requests. Half of the sites ran Google Analytics and set tracking cookies on nearly every probe request. Regression analysis of bidder behavior showed bidders weighted monthly traffic almost as heavily as monthly revenue, and the expected auction price boost from faked traffic vastly exceeded the cost of generating it ([IPM Flippa traffic-fraud study](https://www.ipm-corporation.com/research/falsifying-traffic-counts-to-manipulate-website-auction-marketplaces)) (MEASURED, 2021 data).
- Social media account enforcement: A July 2026 audit of advertised social accounts found 48.00% of TikTok accounts (816 of 1,700), 46.41% of Instagram accounts (939 of 2,023), 18.67% of X accounts (152 of 814), and 5.02% of YouTube channels (315 of 6,271) were inactive or blocked ([PlayerSells block-rate study](https://playersells.com/learn/bought-an-account-and-it-got-suspended-what-actually-happened)) (MEASURED).
- Malicious buyers distorting Chrome extension prices: In August 2026, threat researchers at Socket documented a campaign ("Superior") of 19 malicious Chrome and Edge extensions, 5 of which were purchased from legitimate developers (including one with 70,000 Chrome users) and later updated with crypto-draining malware; two more extensions (QuickLens, listed on ExtensionHub, and ShotBird) turned malicious after ownership transfers in early 2026 ([ExtensionBooster security analysis](https://extensionbooster.net/blog/chrome-extension-ownership-transfer-sell-extension-security-guide/)). Honest buyers of free or low-revenue extensions therefore bid against actors monetizing stolen data or malware (INFERENCE).

## What an agent can and cannot check in public due diligence

An agent with code and browser access can screen listings faster and more thoroughly than a casual human buyer, but it hits hard blind spots wherever private platform data is required.

What an agent CAN check from public data (INFERENCE):

- Archive history via the Wayback Machine: check whether a domain was a repurposed expired domain, changed niches suddenly, or had long periods offline or parked.
- Code and technical quality: download and inspect the full client-side code of any Chrome extension (.crx package) or WordPress.org free plugin (public SVN repository), check for outdated dependencies, Manifest V3 compliance, security flaws, and maintenance burden.
- Storefront and review trends: read every public review on the Chrome Web Store, Apple App Store, Google Play, and WordPress.org to spot fake 5-star review bursts, sudden clusters of 1-star "broken after update" complaints, and release frequency.
- Traffic and search footprint proxies: check Google index counts, sitemap structure, page speed, obvious scaled AI content, ad-network scripts (ads.txt, AdSense/Mediavine tags), and third-party SEO/traffic estimates where publicly visible.
- Seller identity and listing cross-checks: search whether the same seller has listed cloned starter sites repeatedly, whether the product is a reskinned CodeCanyon template, or whether the domain has public trademark conflicts.

What an agent CANNOT verify without owner-gated private access (INFERENCE):

- Real net profit and bank deposits: read-only access to Stripe, PayPal, AdSense, Amazon Associates, App Store Connect, or Google Play Console, plus matching bank statements and expense invoices (ad spend, hosting, freelance writers, refunds, chargebacks).
- Real traffic quality and search penalties: live Google Search Console (manual actions, query-level impression trends) and Google Analytics (bot filtering, direct-traffic spikes, geographic mix).
- True customer churn and support load: live helpdesk tickets, email replies, refund rates, and how many hours the seller actually spends fixing bugs or answering users.
- Legal ownership and hidden liabilities: whether the seller actually owns the IP, whether paid subscribers or users consented to data transfer, and whether the account has prior policy strikes.

## Screening table

| Method | Who pays and why | Rule on AI or automated use and transfer | What the owner must do (once, every time) | Evidence for ordinary buyers | How long until money | Verdict |
|---|---|---|---|---|---|---|
| Buy a small Chrome extension (ExtensionHub, Flippa, Microns) | End users (subscriptions/one-time) or sponsors for a browser utility | Official Chrome Web Store transfer allowed via form ($5 dev fee); Limited Use requires explicit user consent for data transfer ([Chrome Web Store Policies](https://developer.chrome.com/docs/webstore/program-policies/policies)) | Once: $5 dev account, Stripe/payment setup, escrow/APA, tax. Every time: approve purchase, rare policy/legal disputes | Post-purchase ROI dataset UNKNOWN; 64.22% of all extensions have under 100 users (`docs/research/209g_verified_small_automated_businesses.md`); malicious buyers bid up install bases ([ExtensionBooster](https://extensionbooster.net/blog/chrome-extension-ownership-transfer-sell-extension-security-guide/)) | Weeks to months after transfer (immediately if already earning) | TEST |
| Buy a small WordPress plugin (FlipWP, Flippa, Acquire.com) | Website owners paying annual license renewals for a WP feature | Official WordPress.org transfer self-serve under 10,000 active installs; manual review over 10,000 ([WordPress Plugin Handbook](https://developer.wordpress.org/plugins/wordpress-org/transferring-your-plugin-to-a-new-owner/)) | Once: WordPress.org account, Stripe/Freemius/EDD setup, $299 FlipWP fee, APA. Every time: approve purchase, billing/refund escalations | 1.5x to 2.5x annual revenue ([FlipWP](https://flipwp.co/inside-the-valuation-sale/)); live FlipWP listings start at $18.9K ([FlipWP](https://flipwp.co/)); buyer ROI dataset UNKNOWN | Weeks to months after transfer | WATCH |
| Buy a payment-verified micro-SaaS (TrustMRR, Microns, Acquire.com) | Businesses or consumers paying monthly/annual subscriptions | Domain, code, and Stripe billing transferable; payment processor rules on AI-built SaaS mostly silent (see `docs/research/209g_verified_small_automated_businesses.md`) | Once: Stripe/escrow/KYC, APA, hosting, tax. Every time: approve purchase, chargebacks and complex customer support | 65% of non-content/non-FBA digital assets saw ROI decline in EF's 2020 study ([Empire Flippers](https://empireflippers.com/digital-assets-roi-study/)); TrustMRR average 1.4x annual revenue ([ZeroRaised](https://zeroraised.com/blog/where-to-sell-a-saas-business)) | Immediate cash flow after transfer, 18 to 48+ months to recoup price | WATCH |
| Buy a small mobile app (Flippa, Acquire.com, Microns) | App Store / Google Play users via IAP, subscriptions, or AdMob | Official App Store Connect and Google Play transfers allowed; AdMob/Firebase/Sign in with Apple require technical relinking ([Apple](https://developer.apple.com/help/app-store-connect/transfer-an-app/overview-of-app-transfer/); [Google Play](https://support.google.com/googleplay/android-developer/answer/6230247)) | Once: $99/yr Apple + $25 Google Play accounts, tax/bank, APA. Every time: approve purchase, store review appeals | EF 2020 non-content study showed 65% ROI decline ([Empire Flippers](https://empireflippers.com/digital-assets-roi-study/)); Flippa app deals down 15% in H1 2026 (`docs/research/210g_what_small_online_businesses_actually_sold_for.md`) | 30 to 60 days for first store payout after transfer | WATCH |
| Buy a Shopify App Store app (Acquire.com, Flippa, FlipWP) | Shopify merchants paying monthly app subscriptions | Shopify Partner Agreement sec 9.7 prohibits transfer/acquisition without Shopify's prior written consent in its sole discretion ([Shopify Partner Terms](https://www.shopify.com/partners/terms)) | Once: Shopify Partner account, consent request, APA, tax. Every time: merchant support escalations and Shopify compliance | Buyer ROI dataset UNKNOWN; transfer consent is discretionary | Months (consent + migration + payout) | WATCH |
| Buy a niche email newsletter (LetterTrader, Microns, Flippa) | Sponsors and paid subscribers paying for curated email content | Official ownership transfer allowed on Substack and Beehiiv ([Substack](https://support.substack.com/hc/en-us/articles/46921770696340-How-do-I-transfer-ownership-of-my-publication-to-a-new-email-address); [Beehiiv](https://www.beehiiv.com/support/article/31434899303447-transferring-ownership-of-a-publication-or-workspace)) | Once: ESP account, Stripe, APA. Every time: sponsor sales and relationship management if ad-supported | Buyer ROI dataset UNKNOWN; EF newsletter listings median 10 hrs/wk (`docs/research/210g_what_small_online_businesses_actually_sold_for.md`) | Weeks to months | WATCH |
| Buy a small calculator or utility website (Motion Invest, Flippa) | Display ad networks (AdSense, Mediavine Journey) for visitor impressions | Domain transfers cleanly, but AdSense accounts cannot be transferred ([YouTube AdSense help](https://support.google.com/youtube/answer/9914702)); buyer must re-apply and risk denial | Once: domain, hosting, own AdSense/ad-network approval, tax. Every time: approve purchase, ad-policy appeals | Motion Invest median earning listing $131/mo at 28.6x ask (`docs/research/210g_what_small_online_businesses_actually_sold_for.md`); buyer ROI dataset UNKNOWN | 1 to 3 months (waiting for ad approval and $100 threshold) | WATCH |
| Buy a small content or affiliate website (Motion Invest, Flippa, Empire Flippers) | Display ads and Amazon Associates commissions from search traffic | AdSense and Amazon Associates accounts cannot transfer ([YouTube AdSense help](https://support.google.com/youtube/answer/9914702); [Amazon Associates](https://affiliate-program.amazon.com/help/operating/agreement)); Google spam policies penalize scaled AI content | Once: hosting, own AdSense/Associates accounts, APA. Every time: manual recovery if search traffic drops | 36% declined in 2019 EF study ([Empire Flippers](https://empireflippers.com/content-sites-roi/)); 81.1% of HCU-halved sites never recovered ([PageSpeed Matters](https://www.pagespeedmatters.com/resources/data-studies/helpful-content-update-recovery)); Onfolio wrote down millions ([Onfolio 10-K](https://www.sec.gov/Archives/edgar/data/1825452/000165495424004048/R10.htm)) | 1 to 3 months if approved, high risk of permanent traffic loss | OUT |
| Buy a faceless YouTube channel (Motion Invest, Flippa, Empire Flippers) | YouTube Partner Program ad revenue | Brand Account transfer allowed (7-day wait), but AdSense cannot transfer and can only be relinked once every 32 days ([YouTube AdSense help](https://support.google.com/youtube/answer/9914702)); YouTube bans mass-produced AI content (`docs/research/209g_verified_small_automated_businesses.md`) | Once: Google/AdSense account, 7-day Brand Account handoff, tax. Every time: copyright strikes and monetization re-reviews | 5.02% block rate on advertised channels ([PlayerSells](https://playersells.com/learn/bought-an-account-and-it-got-suspended-what-actually-happened)); EF YouTube listings median 8 to 10 hrs/wk (`docs/research/210g_what_small_online_businesses_actually_sold_for.md`); buyer ROI UNKNOWN | 1 to 2 months after 32-day AdSense window | OUT |
| Buy an Amazon KDP book portfolio (Empire Flippers, Flippa) | Amazon readers paying book royalties | KDP forbids multiple accounts and states it cannot move specific books between accounts ([Amazon KDP help](https://kdp.amazon.com/en_US/help/topic/G200634350)) | Once: KDP account, tax/bank, APA. Every time: ad management and Amazon policy disputes | EF 2020 non-content study (including KDP) showed 65% ROI decline ([Empire Flippers](https://empireflippers.com/digital-assets-roi-study/)); small EF KDP listings priced around $38K+ (`docs/research/210g_what_small_online_businesses_actually_sold_for.md`) | 60+ days (KDP royalty delay) | OUT |
| Buy a social media account with income (Instagram, TikTok, X) | Brand sponsors or creator fund payouts | Explicitly prohibited by Instagram, TikTok, and X rules ([PlayerSells](https://playersells.com/learn/bought-an-account-and-it-got-suspended-what-actually-happened)) | BLOCKING: buying violates platform terms and risks permanent ban | Measured block rates on advertised accounts: TikTok 48.00%, Instagram 46.41%, X 18.67% ([PlayerSells](https://playersells.com/learn/bought-an-account-and-it-got-suspended-what-actually-happened)) | High probability of $0 due to ban or seller clawback | OUT |
| Buy an unvetted Flippa dropshipping store or starter site | Online shoppers via paid ads | Shopify TOS prohibits automated access (`docs/research/209d_resale_and_arbitrage_of_goods.md`); Flippa does not vet below $50,000 ([Flippa trust](https://flippa.com/product/trust-and-verifications/)) | Once: Shopify/payment KYC. Every time: paid ads, supplier disputes, chargebacks | IPM study showed faked traffic easily inflates Flippa bids ([IPM](https://www.ipm-corporation.com/research/falsifying-traffic-counts-to-manipulate-website-auction-marketplaces)); FTC done-for-you store medians far below cost (`docs/research/210g_what_small_online_businesses_actually_sold_for.md`) | Rarely recoups cost | OUT |
| Fractional investment in managed online business funds (WebStreet) | Cash distributions and exit proceeds from portfolio managers | Accredited investors only, $60,000 minimum investment in Fund 6 ([Alts.co Fund 6 review](https://alts.co/webstreet-fund-6-review/)); not an agent-operated business | Once: accreditation, $60,000+ wire, K-1 taxes. Every time: none (passive) | WebStreet reported 20.1% (Fund 1), 15.4% (Fund 2), 5.8% (Fund 3), and 13.1% combined life-to-date cash yields as of Oct 2023 ([Alts.co Fund 6 review](https://alts.co/webstreet-fund-6-review/)); 2024 to 2026 realized exit returns UNKNOWN | 9 to 12 months to first distribution, 2 to 4 years to exit | OUT |

## Deep entries

### Deep entry 1: Buying a small browser extension with existing users (Chrome Web Store)

What it is: Buying an existing Chrome extension that already has organic Chrome Web Store installs and either existing subscription revenue (via Stripe or ExtensionPay) or clear utility that can be maintained and improved by an agent.

Steps from nothing to money in the owner's bank:

- AGENT ALONE: Monitor public listings on ExtensionHub, Flippa, Microns, and SideProjectors; download the published extension code (.crx), audit permissions, Manifest V3 compliance, user reviews, install-count history, and competing extensions; prepare a due-diligence scorecard and valuation cap.
- OWNER ONCE: Register a Chrome Web Store developer account ($5 one-time fee), verify identity, set up a Stripe or payment-processor account with US/Idaho tax details, and verify buyer identity on the marketplace or Escrow.com.
- OWNER EVERY TIME (per acquisition): Review the agent's scorecard, inspect the seller's live revenue/analytics dashboard via screen share or read-only invite, sign the Asset Purchase Agreement, fund Escrow.com, accept the Chrome Web Store transfer email, and release escrow only after verifying the item ID is live in the owner's Developer Dashboard.
- BLOCKING: If the extension stores or transmits user data, Chrome Web Store Limited Use policy requires explicit prior consent from users before transferring user data in an acquisition ([Chrome Web Store Program Policies](https://developer.chrome.com/docs/webstore/program-policies/policies)). For simple client-side utility extensions that do not collect user data, this is avoided.
- AGENT ALONE (post-purchase): Maintain code against Chrome updates, fix bugs reported in reviews, improve onboarding and store listing copy, and run automated tests.
- OWNER EVERY TIME (post-purchase exceptions): Handle Stripe chargebacks, legal/trademark notices, or Chrome Web Store policy appeals if an automated review flags an update.

Rules quoted:

- Eligibility and developer registration: Any individual or company can register a Chrome Web Store developer account by agreeing to the Developer Agreement and paying the one-time $5 registration fee ([Chrome Web Store registration docs](https://developer.chrome.com/docs/webstore/register); [Annex investigation](https://secureannex.com/blog/buying-browser-extensions/)). US and Idaho residents are eligible (INFERENCE).
- Transfer rule: "To transfer your Chrome Web Store item to a different developer, submit this form" ([Chrome Web Store registration docs](https://developer.chrome.com/docs/webstore/register)). In a documented transfer test, Google Support confirmed with the seller by email and completed the transfer in about 7 days, keeping the same extension ID, ratings, reviews, and auto-update channel ([Annex investigation](https://secureannex.com/blog/buying-browser-extensions/)).
- User data in an acquisition: "Only transfer user data to third parties ... 4. as part of a merger, acquisition or sale of assets of the developer after obtaining explicit prior consent from the user" ([Chrome Web Store Program Policies](https://developer.chrome.com/docs/webstore/program-policies/policies)).
- Duplicate extensions: "We don't allow any developer, related developer accounts, or their affiliates to submit multiple extensions that provide duplicate experiences or functionality on the Chrome Web Store" ([Chrome Web Store Program Policies](https://developer.chrome.com/docs/webstore/program-policies/policies)).
- AI or automation: Chrome Web Store policies do not forbid AI-written extension code (MEASURED as silent on the policy page; UNKNOWN if future policy changes).
- Marketplace fees: ExtensionHub deals were observed happening off-platform via direct email with no escrow ([Annex investigation](https://secureannex.com/blog/buying-browser-extensions/)); Flippa charges buyers Escrow.com fees (3.25% up to $5,000, $10 minimum, with 20% Flippa discount) plus a temporary $5 card hold ([Flippa escrow help](https://support.flippa.com/hc/en-us/articles/360000774276-Pricing-Escrow-Fees-FlippaPay-Fees-and-Buyer-Verification)).

Evidence it pays for ordinary buyers:

- Measured post-purchase return dataset for Chrome extension buyers: NONE found (UNKNOWN).
- Base rate of the universe: 64.22% of all Chrome extensions have fewer than 100 users, and only 5.57% have 10,000 or more (`docs/research/209g_verified_small_automated_businesses.md`, MEASURED).
- Observed asking prices: ExtensionHub listings ranged from $50 (5 users) to $100,000 (400,000 users) ([Annex investigation](https://secureannex.com/blog/buying-browser-extensions/)). Most cheap listings are free/unmonetized utilities; earning extensions with verified Stripe revenue are rarer and priced on SaaS multiples (INFERENCE).

Competition:

- Legitimate micro-acquirers and indie developers looking for small recurring-revenue tools.
- Unscrupulous data brokers and malware operators who buy free extensions solely for their auto-update channel and install base, as documented in Socket's August 2026 report (5 purchased extensions weaponized) and the March 2026 QuickLens/ShotBird cases ([ExtensionBooster security analysis](https://extensionbooster.net/blog/chrome-extension-ownership-transfer-sell-extension-security-guide/)). This inflates asking prices on free extensions with broad host permissions (INFERENCE).

What the agent can do vs cannot check:

- Agent can inspect the entire published extension source code, permissions manifest, Chrome Web Store review history, and version cadence before contacting a seller.
- Agent cannot verify real Stripe subscription churn, refund rates, or whether the seller inflated install counts with paid/bot installs without private dashboard access.

Money needed before the first dollar and what can be lost:

- $5 Chrome Web Store registration fee, plus acquisition price (hundreds of dollars for a tiny unmonetized utility, or $2,000 to $15,000+ for an extension with verified recurring revenue), plus Escrow.com fee (~2.6% to 3.25%).
- Entire purchase price can be lost if Chrome removes the extension for prior policy violations, if a browser update breaks core functionality, or if revenue was fabricated.

Smallest honest test ($0 paper test):

- Track 10 real Chrome extension listings from ExtensionHub and Flippa without buying; log public metrics and code-audit scores at day 0 and re-check at day 90 (full protocol in the Proposal section).
- Worth more work: at least 7 of 10 tracked extensions remain live on the Chrome Web Store at day 90 with stable or growing weekly user counts and no sudden 1-star breakage wave, AND at least 2 listings pass the public code/economics screen at under $2,000.
- Stop: more than 3 of 10 tracked extensions are removed, broken, or lose over 30% of weekly users within 90 days, or zero honest earning extensions appear in the owner's budget.

Verdict: TEST (paper test only first). Cleanest official transfer mechanism and full public code auditability make this the best candidate to paper-test in this lane.

### Deep entry 2: Buying a small WordPress plugin with recurring license revenue (FlipWP, Flippa)

What it is: Buying a WordPress or WooCommerce plugin that uses a freemium listing on WordPress.org for organic distribution and sells annual pro licenses via Stripe, Easy Digital Downloads, WooCommerce, or Freemius.

Steps from nothing to money in the owner's bank:

- AGENT ALONE: Inspect the free plugin's public PHP/JS code in WordPress.org SVN, active install trend, support-forum unanswered ticket backlog, review sentiment, and WordPress version compatibility; score the listing.
- OWNER ONCE: Create a WordPress.org account, set up Stripe/merchant-of-record (such as Freemius) with US/Idaho tax details, and (if using FlipWP) pay the $299/year buyer membership fee ([FlipWP FAQ](https://flipwp.co/faq/)).
- OWNER EVERY TIME (per acquisition): Verify live license-renewal revenue in Stripe/Freemius/EDD, sign the Asset Purchase Agreement, fund Escrow.com, accept the WordPress.org committer/transfer handoff, and migrate the marketing site and licensing server.
- AGENT ALONE (post-purchase): Maintain PHP and WordPress core compatibility, fix bugs, write documentation, and draft replies to WordPress.org support threads.
- OWNER EVERY TIME (post-purchase exceptions): Handle billing disputes, refund requests, and complex customer escalations.

Rules quoted:

- WordPress.org transfer (under 10,000 active users): "First, add the new user as a committer to the plugin... update the readme.txt to add their userID as an author. Next, go to the Advanced tab and scroll down to the Danger Zone. There you will see a section for Transfer Your Plugin" ([WordPress Plugin Handbook](https://developer.wordpress.org/plugins/wordpress-org/transferring-your-plugin-to-a-new-owner/)).
- WordPress.org transfer (over 10,000 active users): "Email plugins@wordpress.org from the CURRENT owner's email... Most requests are processed without issue, however should a plugin be determined to be critical to the WordPress.org project, or should there be reason to believe the request was invalid... it may be denied or delayed" ([WordPress Plugin Handbook](https://developer.wordpress.org/plugins/wordpress-org/transferring-your-plugin-to-a-new-owner/)).
- FlipWP fees: Buyer membership is "$299 per year"; sellers pay $99 to $499 to list plus 1% above $20,000 ([FlipWP FAQ](https://flipwp.co/faq/)).
- AI or automation: WordPress.org plugin guidelines do not ban AI-assisted code, though plugins must be GPL-compatible and meet security/review standards (UNKNOWN exact AI wording in this lane).

Evidence it pays for ordinary buyers:

- Valuation multiple: FlipWP states most WordPress plugin businesses sell for "1.5 to 2.5 times annual revenue" (18x to 30x monthly revenue) ([FlipWP valuation guide](https://flipwp.co/inside-the-valuation-sale/)).
- Price floor measured: All 10 live listings on FlipWP's homepage on 2026-12-01 asked between $18,900 (a theme at $12.3K TTM revenue) and $650,000; the smallest plugin asked $48,000 ($7.6K ARR) ([FlipWP](https://flipwp.co/)) (MEASURED).
- Post-purchase buyer ROI dataset: NONE found (UNKNOWN). Public acquirer Onfolio Holdings took a $580,284 goodwill impairment on its WordPress-focused BWPS (WP Folio) acquisition in 2023 ([Onfolio 2023 Form 10-K](https://www.sec.gov/Archives/edgar/data/1825452/000165495424004048/R10.htm)) (MEASURED).

Competition:

- Specialized WordPress holding companies (such as Awesome Motive, StellarWP, and indie plugin aggregators) that already have cross-selling lists and support teams and can pay 2x to 2.5x revenue easily (INFERENCE).

What the agent can do vs cannot check:

- Agent can audit the entire free plugin codebase on WordPress.org, read every public support thread to gauge real maintenance burden, and check active install count bands.
- Agent cannot see pro-license renewal rates, churn, refund rates, or private pro-plugin source code until the owner signs an NDA and gets private access.

Money needed before the first dollar and what can be lost:

- $299/year FlipWP membership (if used) plus $15,000 to $50,000+ purchase price for an established plugin (far above a few-hundred-dollar test budget).
- Entire purchase price can be lost if WordPress core absorbs the plugin's feature, a security vulnerability triggers WordPress.org closure, or renewal rates collapse.

Smallest honest test ($0 paper test):

- Track 5 public WordPress plugin listings (from Flippa and public FlipWP/WordPress.org matches) for 90 days without paying the $299 FlipWP fee, logging active-install bands, support-thread volume, and review ratings at day 0 and day 90.
- Worth more work: at least 4 of 5 keep stable or growing active installs with low support volume (under 5 new threads/month) and sub-$10,000 asking prices actually appear on Flippa.
- Stop: asking prices stay above $15,000 or active installs decline across the sample.

Verdict: WATCH. Strong technical fit for an agent, but entry prices ($18,900+ on FlipWP) exceed the owner's small-start threshold.

### Deep entry 3: Buying a payment-verified micro-SaaS (TrustMRR, Microns, Acquire.com)

What it is: Buying a small hosted software product whose revenue is verified directly via a connected payment provider (Stripe, RevenueCat, Polar) rather than seller screenshots.

Steps from nothing to money in the owner's bank:

- AGENT ALONE: Screen public listings on TrustMRR, Microns (free tier, 5-day delay), Acquire.com (Basic free view), and Flippa; test the live product as a user, inspect public landing pages, domain history, backlinks, search visibility, and competitor pricing; compute implied multiple and payback period.
- OWNER ONCE: Set up Stripe (or merchant of record), Escrow.com, cloud hosting account, and US/Idaho tax profile; optionally pay buyer membership ($299/yr Microns or $390/yr Acquire.com) only if ready to negotiate.
- OWNER EVERY TIME (per acquisition): Verify live Stripe/payment-provider dashboard (MRR, churn, refunds, customer concentration), review code repository and IP assignment, sign APA, fund Escrow.com, and complete domain/server/Stripe customer-data transfer.
- AGENT ALONE (post-purchase): Maintain codebase, fix bugs, ship small features, update docs, and draft support responses.
- OWNER EVERY TIME (post-purchase exceptions): Handle Stripe chargebacks, enterprise/custom invoices, and customer acquisition if organic traffic does not sustain churn.

Rules quoted:

- TrustMRR verification and fees: "Revenue is verified by reading data directly from your connected payment provider", with the caveat that "discrepancies of up to 30% can occur depending on the provider and how they handle things like refunds, trials, prorations, and currency conversions" (`docs/research/209g_verified_small_automated_businesses.md`, MEASURED). Transaction fee is 3% split 50/50 (1.5% buyer, 1.5% seller) plus Escrow.com fee ([ZeroRaised comparison](https://zeroraised.com/blog/where-to-sell-a-saas-business)) (STATED).
- Acquire.com buyer fees: Basic is free (public summaries only); Premium is "$390 per year" (up to $250K TTM revenue); Platinum is "$780 per year" (all sizes); "Acquire.com pays the escrow fee as part of its buyer and seller plans" ([Acquire Buyer FAQs](https://help.acquire.com/buyer-faqs-1)) (MEASURED).
- Microns.io buyer fees and entry rules: Free browsing has a 5-day delay; Premium is "$299 per 12 month" or "$40 per month" (non-refundable), with 0% buyer commission; listings must be "at least 5 months old and have paying customers" and profitable ([Microns pricing](https://www.microns.io/pricing)) (MEASURED).
- AI or automation: Payment processors like Stripe do not ban AI-maintained software, though Polar restricts AI content-generation tools and bans automated outreach (`docs/research/209g_verified_small_automated_businesses.md`, MEASURED).

Evidence it pays for ordinary buyers:

- Empire Flippers' 2020 study of non-content, non-FBA digital assets (which included SaaS) found 65% of buyers saw ROI decline, 21% maintained ROI, and 14% increased ROI; one SaaS buyer saw monthly net profit fall 90% ($1,700 to $170) after a front-end redesign and backend issues ([Empire Flippers digital assets ROI study](https://empireflippers.com/digital-assets-roi-study/)) (MEASURED, 2020 data, n=23).
- Multiples: TrustMRR reports a 1.4x annualized revenue average acquired multiple (16.8x monthly revenue) ([ZeroRaised comparison](https://zeroraised.com/blog/where-to-sell-a-saas-business)); Flippa H1 2026 SaaS averaged 2.47x annual profit (29.6x monthly profit); Acquire.com median was 3.9x annual profit (46.8x monthly profit) (`docs/research/210g_what_small_online_businesses_actually_sold_for.md`) (STATED).
- Small SaaS fragility: Empire Flippers' 2026 report warns that "valuations on the smaller scale SaaS likely will fall" and "SEO will be a much more unreliable traffic source for SaaS companies" (`docs/research/210g_what_small_online_businesses_actually_sold_for.md`, STATED).

Competition:

- Thousands of funded micro-PE funds, solo software developers, and search-fund operators browsing Acquire.com, Microns, and TrustMRR daily; well-priced SaaS deals with real recurring revenue receive multiple offers within days (INFERENCE).

What the agent can do vs cannot check:

- Agent can test the live product, inspect frontend code, check TrustMRR's live 30-day revenue feed, verify domain age and search presence, and check whether the product is a thin AI API wrapper.
- Agent cannot see net profit after API/LLM/ad spend (TrustMRR shows gross revenue, not profit), cannot see customer churn or whether revenue came from a single one-time launch spike (such as a Product Hunt day or founder X thread), and cannot audit backend code before NDA.

Money needed before the first dollar and what can be lost:

- $0 to browse TrustMRR/Flippa (or $299 to $390/yr for Microns/Acquire.com), plus $2,000 to $25,000+ purchase price for a micro-SaaS with meaningful recurring revenue, plus Escrow.com and hosting/API costs.
- Entire purchase price can be lost if revenue was a one-time launch spike, if churn exceeds organic signups, or if an upstream API changes pricing or terms.

Smallest honest test ($0 paper test):

- Track 5 payment-verified micro-SaaS for-sale listings on TrustMRR (where live 30-day revenue stays publicly visible) for 90 days without buying; record day-0 revenue and asking price, then measure day-90 revenue.
- Worth more work: at least 4 of 5 hold at least 80% of their day-0 revenue at day 90 without heavy founder social posting, and implied payback is under 24 months of net profit.
- Stop: 3 or more lose over 30% of revenue in 90 days, proving that small for-sale SaaS listings decay immediately once the founder stops promoting them.

Verdict: WATCH. TrustMRR's public live-revenue feed makes this uniquely easy to paper-test for free, though post-purchase churn risk and entry prices argue against buying until the paper test passes.

### Deep entry 4: Buying a small content or affiliate website (Motion Invest, Flippa)

What it is: Buying an existing blog, review site, or affiliate site earning from Google AdSense, Mediavine Journey, or Amazon Associates.

Steps from nothing to money in the owner's bank:

- AGENT ALONE: Screen public listings on Motion Invest and Flippa; check Wayback Machine history, indexed pages, backlink/spam signals, and whether traffic is declining.
- OWNER ONCE: Set up hosting, domain registrar, own Google AdSense account, and own Amazon Associates account with US/Idaho tax details.
- OWNER EVERY TIME (per acquisition): Verify live Google Analytics, Search Console, and ad/affiliate dashboards; sign APA; fund escrow; transfer domain and site files; apply to add the site to the owner's own AdSense and Amazon Associates accounts.
- BLOCKING: AdSense and Amazon Associates accounts cannot be transferred ([YouTube AdSense help](https://support.google.com/youtube/answer/9914702); [Amazon Associates Operating Agreement](https://affiliate-program.amazon.com/help/operating/agreement)). If Google or Amazon rejects the purchased site under the buyer's account, revenue drops to $0 immediately after closing.

Rules quoted:

- AdSense transfer ban: "The AdSense Terms and Conditions or AdSense for YouTube Terms of Service don't permit transfers of account ownership" ([YouTube AdSense help](https://support.google.com/youtube/answer/9914702)).
- Amazon Associates assignment ban: "You may not assign this Agreement, by operation of law or otherwise, without our express prior written approval" ([Amazon Associates Operating Agreement](https://affiliate-program.amazon.com/help/operating/agreement)).
- Google AI content rule: "Using generative AI tools or other similar tools to generate many pages without adding value for users" is scaled content abuse (`docs/research/210g_what_small_online_businesses_actually_sold_for.md`, MEASURED).
- Motion Invest pricing basis: "We do not take expenses into account for most sites under $100,000. Our sites are listed based on the Gross Revenue" ([Motion Invest sell page](https://www.motioninvest.com/sell-site/)).

Evidence it pays for ordinary buyers:

- Even in 2019 (before Google's 2023 to 2026 updates), 36% of Empire Flippers content-site buyers declined within 6 to 24 months, and 63% of declining sites were left alone or only added content/backlinks ([Empire Flippers content ROI study](https://empireflippers.com/content-sites-roi/)) (MEASURED).
- Between 2023 and 2026, 81.1% of sites halved in the September 2023 Helpful Content Update window never recovered ([PageSpeed Matters HCU recovery study](https://www.pagespeedmatters.com/resources/data-studies/helpful-content-update-recovery)), Flippa content deals fell 33.5% in 2025 and 39% in H1 2026 (`docs/research/210g_what_small_online_businesses_actually_sold_for.md`), and Onfolio Holdings repeatedly wrote down acquired content domains ([Onfolio 2025 Form 10-K](https://www.sec.gov/Archives/edgar/data/1825452/000165495426003083/R15.htm)) (MEASURED and STATED).
- On Flippa, IPM's 2021 experiment proved faking Google Analytics traffic was far cheaper than the auction price lift it created ([IPM Flippa traffic-fraud study](https://www.ipm-corporation.com/research/falsifying-traffic-counts-to-manipulate-website-auction-marketplaces)) (MEASURED).

Competition:

- Experienced SEO operators offloading declining sites before the next Google core update; first-time buyers are often the exit liquidity (INFERENCE).

What the agent can do vs cannot check:

- Agent can check archive history, page quality, and public ad tags, but cannot see Google Search Console manual actions or verify whether traffic is organic vs purchased before private access.

Money needed before the first dollar and what can be lost:

- $1,000 to $10,000+ on Motion Invest or Flippa, plus hosting and escrow fees. All of it can be lost in a single Google core update or ad-network rejection.

Smallest honest test:

- None needed to justify buying; only useful as a negative control group in the paper test below.

Verdict: OUT. Structural search decay, non-transferable ad/affiliate accounts, and high traffic-manipulation risk make buying small content sites a poor use of capital.

## Proposal: Zero-dollar 90-day acquisition paper test

Named method: Public-listing paper-acquisition tracker for small Chrome extensions, WordPress plugins, and payment-verified micro-SaaS.

Why this first: No reliable public dataset exists for 2026 post-purchase decay of small software assets under $10,000. Before the owner spends a dollar on a marketplace membership or an acquisition, the agent can run a disciplined 90-day paper portfolio on real live listings using only public data.

Exact protocol (AGENT ALONE, $0 cost, read-only):

1. Select 20 real, live for-sale listings on day 0 across three buckets: 10 Chrome extensions (ExtensionHub and Flippa), 5 WordPress plugins (Flippa and public FlipWP/WordPress.org matches), and 5 payment-verified micro-SaaS (TrustMRR for-sale listings).
2. At day 0, before any outcome is known, record a locked scorecard for each listing: URL, asking price, claimed or API-verified monthly revenue, implied monthly multiple, weekly users or active installs, store rating and review count, Wayback Machine age, code-audit pass/fail (for extensions and WP plugins), and a binary paper decision (BUY or PASS) with a written maximum bid.
3. Re-check all 20 listings at day 30, day 60, and day 90 without interacting with sellers: check whether the asset is still live, whether it sold or relisted at a lower price, current Chrome Web Store weekly users or WordPress.org active installs, new 1-star reviews, and (for TrustMRR SaaS) live 30-day verified revenue.
4. Score the paper BUY picks against the paper PASS picks on 90-day survival and revenue/user stability.

Pre-set decision marks:

- Worth more work (move to owner-approved live due diligence on 1 small asset): at least 75% of paper BUY picks remain live and at or above 85% of their day-0 users or verified revenue at day 90, paper BUY picks outperform paper PASS picks on stability, AND at least 2 clean BUY picks appeared with asking prices under $3,000 (or within whatever cap the owner sets).
- Stop (abandon small acquisitions): more than 30% of paper BUY picks disappear, get delisted, or lose over 25% of users/revenue within 90 days, OR zero legitimate assets pass the code/transfer screen at a sensible price.

## UNKNOWN

- Audited post-purchase ROI and decay rates for 2024 to 2026 buyers of Chrome extensions, WordPress plugins, newsletters, and sub-$25,000 micro-SaaS (no public dataset found).
- Exact fraud and misreported-revenue rate across all Flippa sub-$50,000 listings today (IPM's 2021 study proved traffic-faking economics on 418 listings, but did not measure what share of listings were actually faked).
- Current live status, fees, and verification rules of Tiny Acquisitions (site BLOCKED by robots.txt; third-party November 2026 checks reported site unreachable).
- LetterTrader's (formerly Duuce) current exact commission rate, listing fee, and verification procedure (not published on its public homepage).
- WebStreet's 2024 to 2026 realized full-cycle exit returns after Google's 2023 to 2026 search updates (only 2022 to 2023 interim cash-yield marketing figures were found).
- Share of purchased websites rejected when the new owner applies to Google AdSense or Mediavine Journey under their own account.
- Exact share of Shopify App Store transfer requests approved or denied by Shopify Partner Support under Partner Program Agreement section 9.7.
