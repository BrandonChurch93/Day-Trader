# 210h getting buyers traffic and ad economics
Date: 2026-11-30. Deep dive 210, queue 154.

## Bottom line

Paid cold ads cannot profitably sell a cheap $5 to $15 digital download or a single $25 print-on-demand shirt on the first order because 2026 median acquisition costs run $19 to $56 on Google and $37 to $40 on Meta (INFERENCE from MEASURED benchmarks below).

Free placement on Google Merchant Center and Microsoft Merchant Center is open to API feeds at $0 cost, but free listings do not guarantee impressions and Google blocks eBooks and PDFs from paid Shopping ads (MEASURED).

Pinterest Product Pins block brand-new domains under 9 months old, ban per-pin unapproved automation, and label AI images so users can filter them out (MEASURED).

New AI shopping channels (ChatGPT, Perplexity, Google UCP, Microsoft Copilot, Shopify Agentic) are mostly free to feed today, but measured 2026 studies show they drive 0.12% to 0.26% of store orders, which is too small to carry a new shop alone (MEASURED, INFERENCE).

Affiliate marketplaces do not rescue a zero-audience launch: ShareASale shut down into Awin ($99/mo + 3.5%), Lemon Squeezy is shutting down on March 31, 2027 and closed new sign-ups, Impact Starter costs $30/mo on a 12-month contract, and Gumroad Discover requires $100 in prior genuine sales first (MEASURED).

The only cheap, honest ways to learn in two to four weeks whether a product has real buyers are Amazon Sponsored Products on an existing marketplace listing, small capped Google Search or Reddit Ads click-and-checkout tests on higher-priced goods ($30 to $60+ margin-adjusted), and free Google/Bing merchant feeds paired with email capture (INFERENCE).

## Screening table of every method in the lane

| Method | Where it is sold | Rule on AI-made goods | Rule on automated or agent-run accounts | How a seller gets found by buyers there | Evidence of income for ordinary sellers | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| Google Merchant Center free listings | Own store (Shopify, WooCommerce, custom) | Allowed if product meets policy; eBooks/PDFs allowed in free listings, blocked in Shopping ads (MEASURED) | Merchant API and automated feeds explicitly supported (MEASURED) | Google Search rich results, Shopping tab, Images, Lens, Gemini; no impressions guaranteed (MEASURED) | Free clicks, but new sites without reviews or brand search get low volume (UNKNOWN exact new-store median; INFERENCE) | TEST |
| Microsoft Merchant Center (Bing Shopping free) | Own store | Not restricted on the Product listings policy page (MEASURED) | Content API, feed upload, and Google Merchant Center import explicitly supported (MEASURED) | Unpaid section of Bing shopping tab; automatic opt-in for approved stores (MEASURED) | Free clicks, smaller US search share than Google (UNKNOWN new-store volume) | TEST |
| Pinterest Product Pins (organic + catalog) | Own store | Allowed, but labeled "AI modified" via metadata/classifiers and users can select "see fewer AI Pins" (MEASURED) | Per-pin human choice required for scheduling API; catalog feed sync allowed; domain must be at least 9 months old (MEASURED) | Visual search and home feed recommendations (MEASURED) | Blocked for any new domain under 9 months old (MEASURED) | OUT |
| YouTube and TikTok organic (changes since 209b) | External store or TikTok Shop | 209b already documented YouTube inauthentic/template demonetization and TikTok originality/AI rules; no loosening found in Nov 2026 (MEASURED) | TikTok bans bulk automated posting; YouTube penalizes repetitive automated templates (MEASURED in 209b) | Algorithm feed and search | High competition; 209b showed slow ramp and high demonetization risk (MEASURED in 209b) | WATCH |
| Reddit organic posting and bots | External store | Spam policy explicitly bars generative AI tools that facilitate spam (MEASURED) | Responsible Builder Policy (Oct 2026) requires bots/AI agents to register for an App label and bans automated promotional spam (MEASURED) | Subreddit posts and comments | Automated promotion gets banned; manual genuine participation cannot be delegated to an agent (MEASURED, INFERENCE) | OUT |
| Shopify Shop app internal search | Shopify store | Follows Shop Merchant Guidelines; no blanket AI-goods ban found (MEASURED) | Store catalog syncs automatically via Shopify (MEASURED) | Shop search requires custom domain, long selling history, consistent order volume, and positive reviews (MEASURED) | New stores cannot rank in Shop search without existing order history (MEASURED) | OUT |
| Gumroad Discover internal search | Gumroad | Digital goods allowed under Gumroad rules | No API needed for Discover listing, but risk-team review applies (MEASURED) | Gumroad Discover marketplace (30% flat fee) | Requires at least $100 in genuine prior sales, 1 non-refunded sale on the product, and about 3 weeks of risk review before eligibility (MEASURED) | WATCH |
| Amazon Sponsored Products (paid) | Amazon (KDP, Merch, Seller Central) | Allowed with Amazon AI disclosures where required (e.g. KDP) | Amazon Ads API allows Direct Advertisers to automate their own account after LWA + application approval (MEASURED) | High-intent buyer search directly on Amazon checkout pages | Median $0.89 CPC, 6.9% CVR, $11.78 cost/order; items under $15 show $0.53 CPC and 9.8% CVR (MEASURED) | TEST |
| Google Ads and Performance Max (paid) | Own store | Allowed for compliant goods; eBooks/PDFs blocked from Shopping ads (MEASURED) | Google Ads API allows solo automation via Google Cloud project (developer tokens sunset Sep 9, 2026; automated Explorer/Basic approval) (MEASURED) | Google Search, Shopping, YouTube, Display | Small-store medians: $1.18 Search CPC / 4.7% CVR / $19 CPA; $0.63 PMax CPC / 2.8% CVR / $21 CPA. Broader GoMarble medians: $48.53 PMax CPA, $56.28 Shopping CPA (MEASURED) | TEST |
| Meta Ads (Facebook and Instagram paid) | Own store | Allowed under Meta ad policies | Meta Marketing API allows automating own ad account with Standard access to ads_read and ads_management (MEASURED) | Interruptive feed and Reels impressions | 41,000+ brand median: $15.72 CPM, 1.51% CVR, $39.73 CPA, $74.62 AOV; learning phase needs ~50 sales/week (MEASURED) | WATCH |
| Reddit Ads (paid) | Own store | Allowed under Reddit Ads policies | Reddit Ads API explicitly permits programmatic Campaign Management on own accounts (MEASURED) | Interest and subreddit-targeted feed placements | $5/day floor ($50+/day recommended); third-party CPC estimates $0.50 to $3.00 overall, $1.80 dev tools; CVR/CPA medians UNKNOWN (MEASURED, UNKNOWN) | TEST |
| TikTok Ads (paid) | Own store or TikTok Shop | Allowed under TikTok ad policies | TikTok Marketing API rejects personal emails and individual developers; requires company domain email and public company site (MEASURED) | Short-form video feed | ~$1.00 CPC, ~$10 CPM, $50/day campaign minimum ($20/day ad group minimum); CVR/CPA medians UNKNOWN (MEASURED, UNKNOWN) | OUT |
| Pinterest Ads (paid) | Own store | Allowed under Pinterest ad policies | Catalog and Ads API exist, but Merchant Guidelines block domains under 9 months old for merchant catalogs (MEASURED) | Visual search and home feed ads | ~$0.83 average CPC ($0.50 to $1.50), $3 to $10 CPM, $10 to $50/day typical budget; CVR/CPA medians UNKNOWN (MEASURED, UNKNOWN) | OUT |
| AI shopping channels (ChatGPT, Perplexity, Google UCP, Copilot, Shopify Agentic) | Own store (or Shopify/Etsy) | Follows merchant catalog rules | Feed-based and API/MCP-based by design (MEASURED) | Product cards and checkout inside AI chat assistants | 0.12% to 0.26% of store orders/revenue in 2026 studies; Shopify describes volume as "small" (MEASURED) | WATCH |
| Affiliate networks (Gumroad, Lemon Squeezy, Impact, Awin/ShareASale) | Own store or Gumroad | Follows platform rules | Mostly link/platform managed; Lemon Squeezy shutting down Mar 31, 2027 (MEASURED) | External creators and publishers choose to promote your product | New zero-history sellers rarely attract affiliates; Awin costs $99/mo + 3.5%, Impact costs $30/mo + 2.5% on a 12-mo contract (MEASURED, INFERENCE) | OUT |
| Email capture and automated flows | Own store | Not restricted (must obey CAN-SPAM/GDPR) | Automated welcome, cart, and post-purchase flows are standard API features (MEASURED) | Captures visitors you already brought to your site (4.82% to 6.88% popup opt-in) | Automated flows convert at 2.11% placed order rate ($3.41/email) vs 0.16% for campaigns; requires existing traffic first (MEASURED) | TEST |

## 1. Free placement rules and reality

Google Merchant Center free listings allow eligible products to appear at no cost across Google Search, Shopping tab, Images, Lens, YouTube, Maps, and Gemini, and are turned on by default for most accounts ([Google Merchant Center Help, Free listings](https://support.google.com/merchants/answer/13889434)) (MEASURED). Accounts created through partners submit product data via the Merchant API, and merchants must supply required attributes (id, title, link, image_link, price, description, availability, shipping, return policy) ([Google Merchant Center Help, Free listings](https://support.google.com/merchants/answer/13889434)) (MEASURED). Google warns that enabling free listings "doesn't guarantee that your products will be shown to customers" ([Google Merchant Center Help, Free listings](https://support.google.com/merchants/answer/13889434)) (MEASURED). For digital goods, [Google Merchant Center Help, Unsupported Shopping content](https://support.google.com/merchants/answer/6150006?hl=en) states that eBooks and digital books (including PDFs, ePub, MOBI) are not allowed in Shopping ads, with the explicit note: "This policy only applies to Shopping ads. It does not apply to free listings" (MEASURED). However, services, streaming content, online gaming currency, and recurring-payment digital subscriptions remain disallowed across Shopping ([Google Merchant Center Help, Unsupported Shopping content](https://support.google.com/merchants/answer/6150006?hl=en)) (MEASURED).

Microsoft Merchant Center (Bing Shopping) automatically opts approved stores into unpaid Product listings in the Bing shopping tab at $0 per click ([Microsoft Advertising API Docs, About Product listings](https://learn.microsoft.com/en-us/advertising/msa-help/hlp_ba_conc_bsc_productlistings)) (MEASURED). Stores can submit catalogs via feed file upload, the Content API, or direct Google Merchant Center import ([Microsoft Advertising API Docs, About Product listings](https://learn.microsoft.com/en-us/advertising/msa-help/hlp_ba_conc_bsc_productlistings)) (MEASURED).

Pinterest Product Pins are effectively closed to a brand-new standalone shop run by an agent. First, [Pinterest Merchant Guidelines](https://policy.pinterest.com/en/merchant-guidelines) explicitly bar websites that "Have domain age less than 9 months", have unoriginal descriptions, or sell services (MEASURED). Second, [Pinterest Developer Guidelines](https://policy.pinterest.com/en/developer-guidelines) forbid features that automatically initiate Pin actions without human review: "if your app allows end users to schedule Pin publishing, the end user must choose each Pin to be published" (MEASURED). Third, [Pinterest Newsroom, Introducing Gen AI Labels](https://newsroom.pinterest.com/news/introducing-gen-ai-labels) (April 30, 2025) states that Pinterest uses metadata and automated classifiers to stamp an "AI modified" label on detected AI image Pins and gives users a "see fewer" control in AI-heavy categories such as art, beauty, fashion, and home decor (MEASURED).

YouTube and TikTok organic rules were already covered in `209b_content_and_audience.md` (written 2026-11-27), including YouTube's ban on monetizing repetitive templated AI content and TikTok's originality and bulk-automation restrictions. No policy loosening has occurred since 209b (MEASURED).

Reddit organic self-promotion and bots are strictly barred for automated selling. [Reddit Help, Spam](https://support.reddithelp.com/hc/en-us/articles/360043504051-Spam) (updated October 30, 2026) prohibits "Using tools (e.g., bots, generative AI tools) that may break Reddit or facilitate the proliferation of spam" and cites "Programming a bot that continuously promotes specific products or services within a community or across many communities" as a direct violation (MEASURED). [Reddit Help, Responsible Builder Policy](https://support.reddithelp.com/hc/en-us/articles/42728983564564-Responsible-Builder-Policy) (updated October 5, 2026) applies to "bots, AI agents, or non-human operated accounts", requires them to register for an App profile label, bans mixed-use accounts, requires explicit user consent for private messages, and bans automated promotional posts or comments across subreddits (MEASURED).

Marketplace internal search rarely hands free traffic to a zero-sales newcomer. On Shopify's Shop app, [Shopify Help Center, Setting up the Shop channel](https://help.shopify.com/en/manual/online-sales-channels/shop/setup) states that displaying in Shop search requires a custom domain, a custom store name, and "a long history of selling on Shopify, a consistent volume of orders, and positive customer reviews" (MEASURED). On Gumroad, [Kendeepp's October 2026 Gumroad Discover deep dive](https://kendeepp.hashnode.dev/gumroad-discover-eligibility-ranking-deep-dive) (citing Gumroad Help articles archived October 15, 2026) documents that Gumroad Discover requires at least $100 USD in genuine prior sales (self-purchases excluded), at least 1 non-refunded sale on the product, and roughly a 3-week risk-team review before Discover turns on, after which Gumroad takes a flat 30% fee on Discover sales (STATED).

## 2. Paid placement run by software and break-even arithmetic

Each major ad network treats programmatic API control differently:

- Google Ads and Performance Max: On September 9, 2026, Google sunset developer tokens and moved API access directly to Google Cloud projects ([Google Ads API Docs, Developer token](https://developers.google.com/google-ads/api/docs/api-policy/developer-token), updated November 13, 2026) (MEASURED). Individual developers and companies no longer need a manager account; enabling the API gives Test access, and applying for Explorer access (up to 2,880 production operations/day) or Basic access (after brand verification) uses automated review and approval in most cases ([Google Ads API Docs, Developer token](https://developers.google.com/google-ads/api/docs/api-policy/developer-token)) (MEASURED). Official minimum spend is $0, though [TrackBee 2026 Ad Cost Benchmarks](https://www.trackbee.ai/blog/ad-cost-benchmarks) notes typical SMB budgets of $12 to $50/day (STATED).
- Meta Ads: [Meta for Developers, Marketing API Authorization](https://developers.facebook.com/documentation/ads-commerce/marketing-api/get-started/authorization/) states that Business apps are automatically approved for standard access to `ads_read` and `ads_management`, which "are sufficient" when "your app is only managing your ad account" (MEASURED). Upgrading from Limited to Full access requires 500 API calls in 15 days with under 15% error rate ([Meta for Developers, Marketing API Authorization](https://developers.facebook.com/documentation/ads-commerce/marketing-api/get-started/authorization/)) (MEASURED). Meta sets no single global minimum, suggests at least $5 over six days, and requires about 50 conversions per week per ad set to exit the learning phase ([MoonDesk Media 2026 Facebook Ads Cost](https://moondeskmedia.com/blog/how-much-do-facebook-ads-cost)) (STATED).
- Amazon Ads: [Amazon Ads API](https://advertising.amazon.com/about-api) (updated October 24, 2026) allows Direct Advertisers to apply to automate their own advertising accounts via Login with Amazon OAuth 2.0 (MEASURED). [Amazon Ads Getting Started Guide](https://advertising.amazon.com/library/guides/getting-started-with-sponsored-ads) recommends a minimum daily budget of $10 in the United States (MEASURED).
- Reddit Ads: [Reddit Ads API Terms](https://business.reddithelp.com/s/article/Reddit-Ads-API-Terms) permit programmatic Campaign Management ("initiate, modify, and/or manage Ads on the Ads Platform") on authorized ad accounts, subject to Reddit's review discretion (MEASURED). Reddit enforces a $5/day per ad group floor and $0.10 minimum CPC bid in the US, UK, and Canada, though Reddit's help center recommends at least $50/day per ad group to test ([The Board, Reddit Ads 2026](https://toptheboard.com/compare/reddit-ads)) (STATED).
- TikTok Ads: [Hermoso TikTok Marketing API Access Guide](https://hermoso.ai/guides/tiktok-marketing-api-access/) (November 24, 2026) quotes TikTok's onboarding rules stating that applicants need a verified company-domain email and public company website and that TikTok is "unable to onboard personal accounts or individual developers" (STATED). Minimum spend is $50/day per campaign and $20/day per ad group ([TrackBee 2026 Ad Cost Benchmarks](https://www.trackbee.ai/blog/ad-cost-benchmarks)) (STATED).
- Pinterest Ads: Typical budgets are $10 to $50/day ($20+/day for conversion campaigns) ([TrackBee 2026 Ad Cost Benchmarks](https://www.trackbee.ai/blog/ad-cost-benchmarks)) (STATED), while merchant catalog eligibility remains blocked for domains under 9 months old ([Pinterest Merchant Guidelines](https://policy.pinterest.com/en/merchant-guidelines)) (MEASURED).

Published 2026 ecommerce ad benchmarks opened in this session:

| Platform and source | Sample and period | Median or typical CPC | Median CVR | Median CPA / cost per order | Minimum or practical daily spend |
| --- | --- | --- | --- | --- | --- |
| Google Search ([StoreYa 2026](https://www.storeya.com/resources/google-ads-benchmarks-ecommerce-2026)) | Small ecommerce stores on StoreYa, Nov 2024 to Oct 2026 (sample count not stated) | $1.18 (STATED) | 4.7% (STATED) | $19.00 (STATED) | No hard floor; $12 to $50/day typical ([TrackBee](https://www.trackbee.ai/blog/ad-cost-benchmarks)) |
| Google Performance Max ([StoreYa 2026](https://www.storeya.com/resources/google-ads-benchmarks-ecommerce-2026)) | Same StoreYa ecommerce dataset | $0.63 (STATED) | 2.8% (STATED) | $21.00 (STATED) | Same as above |
| Google Performance Max ([GoMarble Oct 2026](https://www.gomarble.ai/library/research/google-shopping-ads-benchmarks/)) | 150 CPC / 470 CVR / 120 CPA accounts (Oct 2026) | $1.38 (MEASURED) | 2.84% (MEASURED) | $48.53 (MEASURED) | Same as above |
| Google Standard Shopping ([GoMarble Oct 2026](https://www.gomarble.ai/library/research/google-shopping-ads-benchmarks/)) | 66 CPC / 130 CVR / 44 CPA accounts (Oct 2026) | $1.46 (MEASURED) | 2.42% (MEASURED) | $56.28 (MEASURED) | Same as above (note: eBooks/PDFs blocked) |
| Meta Ads, all ecommerce ([MoonDesk Media / Triple Whale](https://moondeskmedia.com/blog/how-much-do-facebook-ads-cost)) | 41,000+ brands, Nov 2025 to Oct 2026 | $1.09 US link CPC (Birch Oct 2026) (STATED) | 1.51% (MEASURED) | $39.73 ($74.62 AOV, 1.88 ROAS) (MEASURED) | $5/6 days floor; ~$267/day to hit 50 sales/wk learning |
| Meta Ads, apparel ([MoonDesk Media / Triple Whale](https://moondeskmedia.com/blog/how-much-do-facebook-ads-cost)) | Subset of 41,000+ brands, Nov 2025 to Oct 2026 | $0.22 to $1.09 range (STATED) | 1.49% (MEASURED) | $37.41 ($88.60 AOV, 2.26 ROAS) (MEASURED) | Same as above |
| Amazon Ads, all tiers ([Sellrbox 2026](https://sellrbox.com/research/amazon-advertising-benchmarks/statistics)) | 85 to 90 businesses (Nov 2026 study) | $0.89 (MEASURED) | 6.9% (MEASURED) | $11.78 (33% ACOS) (MEASURED) | $10/day US recommended ([Amazon Ads](https://advertising.amazon.com/library/guides/getting-started-with-sponsored-ads)) |
| Amazon Ads, items under $15 ([Sellrbox 2026](https://sellrbox.com/research/amazon-advertising-benchmarks/statistics)) | Price-tier slice of 2026 study | $0.53 (MEASURED) | 9.8% (MEASURED) | $5.41 implied ($0.53 / 0.098; 37% ACOS) (INFERENCE) | $10/day US recommended |
| TikTok Ads ([TrackBee 2026](https://www.trackbee.ai/blog/ad-cost-benchmarks)) | 2026 DTC benchmark synthesis | ~$1.00 (STATED) | UNKNOWN | UNKNOWN | $50/day campaign / $20/day ad group minimum |
| Pinterest Ads ([TrackBee 2026](https://www.trackbee.ai/blog/ad-cost-benchmarks)) | 2026 DTC benchmark synthesis | ~$0.83 ($0.50 to $1.50) (STATED) | UNKNOWN | UNKNOWN | $10 to $50/day ($20+/day conversions) |
| Reddit Ads ([The Board 2026](https://toptheboard.com/compare/reddit-ads)) | Third-party estimates (Benly Mar 2026, Recho Jan 2026) | $0.50 to $3.00 ($1.80 dev tools; $3.50 US avg) (STATED) | UNKNOWN | UNKNOWN | $5/day floor ($50+/day recommended) |

### Break-even arithmetic for cheap digital goods and print-on-demand (INFERENCE)

Every line below is labeled INFERENCE and uses the exact formula:

\[ \text{Break-even Selling Price} = \frac{\text{CPA}}{\text{Gross Margin}} \quad \text{where} \quad \text{CPA} = \frac{\text{CPC}}{\text{CVR}} \]

Case A: Cheap digital good (example: template, workbook, code pack, or niche tool) with 85% gross margin after ~15% payment processing, Merchant of Record fees, and refunds (so a $10 product yields $8.50 gross profit per sale):

- On Meta Ads at the $39.73 median CPA: a $10 digital product loses $31.23 per sale. Break-even on first order requires a selling price of $39.73 / 0.85 = $46.74.
- On Google Search at StoreYa's $19.00 small-store median CPA: a $10 digital product loses $10.50 per sale. Break-even requires a selling price of $19.00 / 0.85 = $22.35.
- On Google PMax at GoMarble's $48.53 median CPA: break-even requires a selling price of $48.53 / 0.85 = $57.09.
- On Amazon Ads at the $11.78 overall median CPA: at 85% margin, break-even requires $11.78 / 0.85 = $13.86 (note: Amazon KDP and Seller Central take 15% to 65% royalties/fees, so at 55% net margin after Amazon fees, break-even requires $11.78 / 0.55 = $21.42; in the under-$15 tier with $5.41 implied CPA and 55% margin, break-even requires $5.41 / 0.55 = $9.84).
- On Reddit Ads at a $0.50 low-end CPC and an assumed 2.0% CVR ($25.00 CPA): break-even at 85% margin requires $25.00 / 0.85 = $29.41. At $1.80 CPC and 2.0% CVR ($90.00 CPA), break-even requires $105.88.
- On TikTok Ads at ~$1.00 CPC and Meta's 1.51% CVR ($66.23 CPA): break-even at 85% margin requires $77.91.

Case B: Print-on-demand (POD) physical good (example: $25 graphic t-shirt or $20 mug) with 35% gross margin after print-provider base cost, shipping subsidy, and ~3% card fee (so a $25 shirt yields $8.75 gross profit per sale):

- On Meta Ads at the $37.41 apparel median CPA: a single $25 shirt loses $28.66 per sale. Break-even on first order requires an average order value (AOV) of $37.41 / 0.35 = $106.89. Notably, Triple Whale's actual apparel median AOV is $88.60, showing that even established apparel brands often lose money on first-order Meta acquisition and rely on repeat buyers.
- On Google PMax at StoreYa's $21.00 median CPA: break-even at 35% margin requires AOV of $21.00 / 0.35 = $60.00. At GoMarble's $48.53 median CPA, break-even requires AOV of $48.53 / 0.35 = $138.66.
- On Amazon Ads at $11.78 median CPA: after print cost plus Amazon's ~15% referral fee, POD margin is typically 25% to 35%, requiring an AOV of $33.66 (at 35% margin) to $47.12 (at 25% margin) to break even on ad-bought orders.

Conclusion from the math (INFERENCE): Any solo store planning to buy cold traffic from Google, Meta, TikTok, or Reddit needs either a digital product priced at $29 to $60+ (or recurring subscription with $60+ lifetime value) or a physical bundle with $75 to $120+ AOV. Cold paid ads on $9 PDFs or $25 single POD shirts are mathematically negative.

## 3. New AI shopping channels in 2026

All five major AI shopping ecosystems opened merchant feed or protocol paths by late 2026, mostly at $0 extra commission, but actual order volume remains tiny.

- ChatGPT shopping and Instant Checkout: OpenAI reversed course on standalone in-chat checkout in 2026. [OpenAI, Instant Checkout for merchants in ChatGPT](https://openai.com/chatgpt/search-product-discovery) (published November 29, 2026) states: "We're moving away from a standalone Instant Checkout experience in ChatGPT and prioritizing better shopping discovery and merchant-owned checkout experiences" and "There are no fees on purchases that start in ChatGPT" (MEASURED). Shopify and Etsy catalogs are integrated automatically; other merchants apply to join a waitlist for SFTP/API feed integration while OpenAI builds a self-service merchant portal ([OpenAI, Instant Checkout for merchants in ChatGPT](https://openai.com/chatgpt/search-product-discovery)) (MEASURED).
- Perplexity Merchant Program: [Perplexity AI, Shop like a Pro](https://www.perplexity.ai/hub/blog/shop-like-a-pro) (originally November 18, 2024; still active) states the program is "free for merchants", offers Buy with Pro checkout and product-index inclusion, and targets "large retailer" sign-ups via an application form (MEASURED).
- Google Universal Commerce Protocol (UCP) and Agent Payments Protocol (AP2): [Google Merchant Center Help, About UCP](https://support.google.com/merchants/answer/16837055) describes UCP as an open standard enabling a native "Buy" button inside AI Mode in Google Search and Gemini using Google Pay while keeping the seller as merchant of record; eligibility is currently limited to "select merchants" in the US, Canada, and Australia (MEASURED). [Google for Developers, UCP FAQ](https://developers.google.com/merchant/ucp/faq) explains that UCP orchestrates discovery-to-checkout while AP2 is the specialized payment layer for autonomous agent-led payments; no platform fee is stated (MEASURED).
- Shopify Agentic Storefronts and Agentic plan: [Shopify Help Center, Shopify Agentic plan](https://help.shopify.com/en/manual/intro-to-shopify/pricing-plans/plans-features/shopify-agentic-plan) offers a $0/month plan allowing non-Shopify merchants to push products into Shopify Catalog and sell through AI channels (paying normal Shopify Payments or third-party transaction fees on completed checkouts), though Shopify notes eligibility does not guarantee display in any AI answer (MEASURED).
- Microsoft Copilot Checkout: [Microsoft Advertising, Agentic Commerce](https://www.about.ads.microsoft.com/en/solutions/technology/agentic-commerce) (November 3, 2026) states that Copilot Checkout is open to English-language merchants selling to US buyers in USD, keeps the seller as merchant of record, automatically enrolls Shopify merchants, and lets non-Shopify merchants connect via Microsoft Merchant Center with a UCP-compliant feed or Stripe's Agentic Commerce Suite; no commission is listed (MEASURED).

Measured 2026 order volume and revenue share across AI shopping channels ([CBI Digital, How Much Revenue AI Search Drives for Ecommerce](https://www.cbidigital.com/insights/how-much-revenue-ai-search-drives-for-ecommerce), October 27, 2026):

- Ethercycle (10 established US Shopify stores through October 21, 2026): AI assistants drove 0.12% of revenue (at most 0.20% adjusted for untagged visits) (MEASURED).
- Shero Commerce (73 stores, September 2025 to September 2026): AI assistants drove 0.21% of sessions and 0.26% of orders, with ChatGPT accounting for 88.1% of AI visits; AI visits converted slightly better than Google organic (1.27% vs 1.09%) (MEASURED).
- Shopify (Q2 2026): described AI order volume relative to its $116 billion GMV as "small", even while AI traffic and orders tripled year over year (MEASURED).

Takeaway (INFERENCE): Connecting free feeds to Google Merchant Center, Microsoft Merchant Center, and Shopify's $0 Agentic plan is cheap option value, but 0.12% to 0.26% order share means a brand-new shop will get near-zero orders from AI shopping channels alone in 2026.

## 4. Affiliate programmes and whether a new seller attracts any

- Lemon Squeezy Affiliates: [Lemon Squeezy Docs, Becoming an Affiliate](https://docs.lemonsqueezy.com/help/affiliates/becoming-an-affiliate) carries a top banner stating: "Lemon Squeezy is no longer accepting new sign-ups and will shut down on March 31, 2027" (MEASURED). Previously it charged merchants an extra 3% of the total referred order (tax included) on top of normal fees plus 2% from affiliate payouts ([Lemon Squeezy Docs, Affiliate Fees](https://docs.lemonsqueezy.com/help/affiliates-for-merchants/fees)) (MEASURED). It is dead for any new seller.
- Gumroad Affiliates: Products listed on Gumroad Discover are automatically enrolled in Gumroad Affiliates at a fixed 10% commission with a 7-day cookie, but a new seller cannot enter Discover until passing $100 in genuine non-self sales and a roughly 3-week risk review ([Kendeepp Gumroad Discover deep dive](https://kendeepp.hashnode.dev/gumroad-discover-eligibility-ranking-deep-dive)) (STATED).
- Impact.com: [Impact.com Pricing](https://impact.com/pricing/) lists Starter at $30/month plus 2.5% of revenue (limited to supported ecommerce platforms like Shopify/WooCommerce on a 12-month contract per [Theory Road Awin vs Impact](https://www.theoryroad.com/insights/awin-vs-impact)) and Essentials at $500/month (MEASURED, STATED).
- ShareASale and Awin: ShareASale was retired into Awin by the end of 2025; Awin's entry tier (Awin Access) costs $99/month plus 3.5% of each tracked sale value with a 3-month minimum ([Theory Road Awin vs Impact](https://www.theoryroad.com/insights/awin-vs-impact), November 5, 2026) (STATED).

Does a brand-new seller attract affiliates (INFERENCE)? Almost never. Experienced affiliates evaluate earnings per click (EPC), proven conversion rates, and refund rates before spending audience trust. Paying $30 to $99/month to sit in an affiliate directory with zero sales history brings coupon-extension sites rather than real demand. Affiliates work after a product already converts cold traffic on its own.

## 5. Email capture and repeat buyers

Email cannot create your first visitor, but it is the main lever that turns a break-even paid click into a profitable customer.

- Capture rate: [Alia Popups 2026 Benchmarks](https://www.aliapopups.com/blog/how-to-increase-email-popup-conversion-rates-benchmarks-tactics) reports a 4.82% overall popup conversion rate in 2026 and a 6.88% average for ecommerce sites (STATED).
- Conversion rate and revenue per send: [Salt Pot Digital 2026 Ecommerce Email Benchmarks](https://saltpotdigital.com/guides/ecommerce-email-marketing-benchmarks) cites Klaviyo's 2026 benchmark across 183,000+ brands showing 0.16% placed order rate for broadcast campaigns vs 2.11% placed order rate for automated flows (a 13x gap), and Omnisend's 2025 benchmark across 27,000+ brands showing $0.155 revenue per campaign email vs $3.41 per automated email (22x higher) (MEASURED). Klaviyo's abandoned cart flow benchmark shows a 3.33% placed order rate and $3.65 revenue per recipient (2023 data across 143,000+ flows; note older date) ([Salt Pot Digital](https://saltpotdigital.com/guides/ecommerce-email-marketing-benchmarks)) (MEASURED).

Arithmetic check (INFERENCE): If 1,000 paid clicks arrive at $1.00 each ($1,000 spend), a 6.88% popup captures ~69 emails. Even if 2.11% of those 69 subscribers buy from an automated welcome flow, that adds only ~1.5 orders on the first pass. Email capture is essential infrastructure once a store has steady traffic or repeat-purchase goods, not a substitute for initial demand.

## Deep entries for the best four methods

### Method 1: Amazon Sponsored Products on an existing Amazon listing

Steps from nothing to money in the owner's bank:
- OWNER ONCE: Open Amazon Seller Central or KDP account, pass identity, tax (W-9/TIN), and bank verification, and attach a billing card for Amazon Ads.
- AGENT ALONE: Research keyword volume and competitor price tiers, draft listing copy, images, and initial Sponsored Products keyword structure.
- OWNER ONCE: Publish the first product (or approve KDP/FBA/FBM setup) and complete Login with Amazon (LWA) OAuth registration for Amazon Ads API Direct Advertiser access.
- AGENT ALONE: Call Amazon Ads API daily to launch exact-match and auto keyword campaigns, pause zero-conversion keywords, trim bids, and log ACOS/CVR.
- OWNER EVERY TIME (only if physical): Fulfill or restock inventory (skipped if KDP digital/print-on-demand book or Merch on Demand).
- BLOCKING: Achieving enough organic review velocity and sub-35% ACOS so the product remains profitable after Amazon's referral/royalty fees.

Rules quoted with links:
- API automation: [Amazon Ads API](https://advertising.amazon.com/about-api) states: "Advertisers can use the Amazon Ads API to automate, scale, and optimize advertising activities and reporting. Request registration to access the Amazon Ads API on behalf of your own advertising account" (MEASURED).
- Minimum spend: [Amazon Ads Getting Started Guide](https://advertising.amazon.com/library/guides/getting-started-with-sponsored-ads) recommends "$10" minimum daily budget in the US (MEASURED).
- Fees, payouts, taxes/identity: Amazon Seller Central/KDP require government ID, tax form (W-9), and bank details; payout cycles are biweekly (Seller Central) or monthly ~60 days after month-end (KDP) (STATED; exact Seller Central fee schedule varies by category and was not re-opened in this lane).

Evidence it pays:
- [Sellrbox 2026 Amazon Advertising Statistics](https://sellrbox.com/research/amazon-advertising-benchmarks/statistics) (85 to 90 businesses) reports a median $0.89 CPC, 6.9% ad conversion rate, $11.78 cost per ad order, and 33% ACOS; items under $15 show $0.53 CPC and 9.8% CVR (MEASURED). This is 3x to 4x higher conversion rate than cold off-Amazon ads because shoppers are already logged in with payment saved (INFERENCE).

How buyers find a new seller:
- Exact keyword search on Amazon places Sponsored Products at the top of search results on day one, bypassing the cold-start zero-traffic problem of a standalone website (INFERENCE).

Who is already doing this with AI and how crowded:
- Extremely crowded in low-effort KDP notebooks, generic Merch shirts, and drop-shipped gadgets; less crowded in tightly scoped technical guides, specialized printables/workbooks, or unique physical accessories with real differentiation (INFERENCE).

What the agent can truly make vs cannot check without a person:
- Agent can write listings, run keyword research, manage bids via API, and analyze search-term reports. Agent cannot physically inspect print/product quality, test unboxing, or legally sign Amazon seller/tax agreements.

Costs before first dollar and running costs:
- $0 to $39.99/month (KDP is $0; Seller Central Professional is $39.99/mo), plus $10/day test ad spend ($140 to $280 for a 2 to 4 week test) (MEASURED/INFERENCE).

Smallest honest real-world test with fixed pass/fail marks:
- Spend $150 over 15 days ($10/day) on exact-match Sponsored Products for one Amazon-listed product priced so net margin after Amazon fees is at least $12 (or >=$6 for under-$15 tier).
- Pass: >= 6.0% ad conversion rate AND ACOS <= 40% (or cost per order <= gross margin per unit) after at least 100 clicks.
- Fail: < 3.0% conversion rate after 100 clicks or cost per order > 1.5x gross margin.

Verdict: TEST.

### Method 2: Google Merchant Center free listings plus capped Google Search paid demand test

Steps from nothing to money in the owner's bank:
- OWNER ONCE: Register a custom domain, set up a simple checkout (Stripe or Shopify), complete tax/identity/bank onboarding, and open Google Merchant Center, Microsoft Merchant Center, and a Google Ads + Google Cloud project.
- OWNER ONCE: Complete Google Cloud brand verification for Google Ads API Explorer/Basic access and attach a billing card with a hard monthly spend cap.
- AGENT ALONE: Publish product pages with clean schema, push the product feed to Google Merchant Center and Microsoft Merchant Center (Merchant API / Content API), and launch a tightly scoped exact-match Google Search test campaign via Google Ads API.
- AGENT ALONE: Pull daily click, search-term, and checkout conversion metrics via API; add negative keywords and pause non-converting terms.
- BLOCKING: Getting Google Merchant Center approval without "misrepresentation" suspension on a brand-new site, and achieving a selling price high enough ($30 to $60+ margin-adjusted) to clear Google's $19+ median CPA.

Rules quoted with links:
- Free listings: [Google Merchant Center Help, Free listings](https://support.google.com/merchants/answer/13889434) allows free product placement across Search, Shopping, Images, Lens, YouTube, and Gemini via partner/Merchant API feeds, requiring return policy and shipping attributes (MEASURED).
- Digital goods restriction: [Google Merchant Center Help, Unsupported Shopping content](https://support.google.com/merchants/answer/6150006?hl=en) bans eBooks and PDFs from paid Shopping ads ("This policy only applies to Shopping ads. It does not apply to free listings") and bans services and recurring digital subscriptions (MEASURED).
- API automation: [Google Ads API Docs, Developer token](https://developers.google.com/google-ads/api/docs/api-policy/developer-token) confirms developer tokens sunset on September 9, 2026; solo developers now get automated Explorer/Basic production API access directly in Google Cloud Console without a manager account (MEASURED).

Evidence it pays:
- [StoreYa 2026 Google Ads Benchmarks](https://www.storeya.com/resources/google-ads-benchmarks-ecommerce-2026) reports small-store medians of $1.18 CPC, 4.7% CVR, and $19 CPA on Google Search, and $0.63 CPC, 2.8% CVR, $21 CPA on PMax (STATED). [GoMarble October 2026 Benchmarks](https://www.gomarble.ai/library/research/google-shopping-ads-benchmarks/) reports higher medians ($1.38 CPC, 2.84% CVR, $48.53 CPA on PMax; $1.46 CPC, 2.42% CVR, $56.28 CPA on Shopping) (MEASURED).

How buyers find a new seller:
- Buyers type high-intent problem or product queries into Google or Bing; paid Search tests demand immediately while free GMC/MMC feeds accumulate slow organic clicks at $0 marginal cost (INFERENCE).

Who is already doing this with AI and how crowded:
- Very crowded for generic software templates and dropshipped goods; viable for narrow B2B/prosumer digital tools or specialized physical bundles priced $40+ where high-intent exact-match keywords exist (INFERENCE).

What the agent can truly make vs cannot check without a person:
- Agent can build the landing page, generate Merchant Center feeds, call the Google Ads API, manage negative keywords, and run A/B copy tests. Agent cannot verify a real business address/phone for GMC trust checks or handle phone/ID verification.

Costs before first dollar and running costs:
- ~$12/year domain + $0 to $39/mo store host + $150 to $300 ad test budget (INFERENCE).

Smallest honest real-world test with fixed pass/fail marks:
- Run a $200 exact-match Google Search campaign ($10/day for 20 days) pointing to one product priced at >= $39 (with >= $30 gross margin) while free Google and Bing merchant feeds run in parallel.
- Pass: >= 3.0% checkout conversion rate AND CPA <= 1.0x gross margin per unit after >= 120 high-intent clicks.
- Fail: < 1.0% conversion rate (or zero sales) after 120 clicks, or CPA > 2.0x gross margin.

Verdict: TEST.

### Method 3: Reddit Ads API-driven niche demand test

Steps from nothing to money in the owner's bank:
- OWNER ONCE: Set up store checkout (Stripe/Shopify), tax/bank details, Reddit Ads account with billing card, and authorize Reddit Ads API OAuth credentials.
- AGENT ALONE: Identify 5 to 10 high-intent niche subreddits, write native plain-text ad copy (no hype), launch $5 to $15/day ad groups via Reddit Ads API, and track click-to-checkout and email-capture rates.
- AGENT ALONE: Pause high-CPC or low-CTR subreddits daily via API and reallocate budget to top performers.
- BLOCKING: Converting skeptical Reddit users directly on a cold click; Reddit users click ads at lower purchase intent than Amazon or Google Search buyers (INFERENCE).

Rules quoted with links:
- Organic vs paid separation: [Reddit Help, Spam](https://support.reddithelp.com/hc/en-us/articles/360043504051-Spam) explicitly tells businesses promoting their own products to "consider advertising opportunities using our self-serve platform" rather than running organic promotional bots (MEASURED).
- API automation: [Reddit Ads API Terms](https://business.reddithelp.com/s/article/Reddit-Ads-API-Terms) explicitly permit using the Ads API for automated Campaign Management, while forbidding combining Ads API data with Reddit Data API user content or building external user profiles (MEASURED).
- Minimum spend: $5/day per ad group enforced floor, $0.10 minimum CPC bid; Reddit recommends $50+/day for scale ([The Board, Reddit Ads 2026](https://toptheboard.com/compare/reddit-ads)) (STATED).

Evidence it pays:
- Third-party 2026 CPC estimates run $0.50 to $3.00 overall and $1.80 in developer tools ([The Board, Reddit Ads 2026](https://toptheboard.com/compare/reddit-ads)) (STATED). Published ecommerce CVR and CPA medians for Reddit Ads are UNKNOWN in sources opened this session.

How buyers find a new seller:
- Subreddit targeting puts a niche offer directly in front of hobbyists, developers, or small-business operators without needing an existing following or SEO history (INFERENCE).

Who is already doing this with AI and how crowded:
- Growing number of indie SaaS and dev-tool founders advertise on Reddit; still cheaper and less saturated in narrow hobby/technical subreddits than Meta or Google Search (INFERENCE).

What the agent can truly make vs cannot check without a person:
- Agent can build landing pages, draft ad variants, and manage Reddit Ads campaigns via API. Agent cannot tell by itself whether a creative feels culturally tone-deaf to a specific subreddit community without reading live user comments and human review.

Costs before first dollar and running costs:
- ~$12/year domain + $0 to $39/mo store host + $75 to $150 test spend ($5 to $10/day for 15 days) (INFERENCE).

Smallest honest real-world test with fixed pass/fail marks:
- Spend $100 over 14 days ($7/day) across 3 to 5 tightly matched subreddits pointing to one $35+ digital product (or a free sample + email opt-in leading to a $35+ offer).
- Pass: CPC <= $1.00 AND either >= 2.0% direct purchase rate (CPA <= $50 on a $60+ product) OR >= 10% email opt-in rate with >= 2 paid conversions from the welcome sequence.
- Fail: CPC > $2.00 with zero purchases and < 3% email opt-in after 80+ clicks.

Verdict: TEST.

### Method 4: Email capture plus automated welcome and cart-recovery flows (multiplier layer)

Steps from nothing to money in the owner's bank:
- OWNER ONCE: Open an email provider account (e.g., Klaviyo, Omnisend, or Resend/Buttondown), verify SPF/DKIM/DMARC DNS records on the store domain, and add a real physical mailing address for CAN-SPAM compliance.
- AGENT ALONE: Build a single-field opt-in offer (e.g., free mini-template or 10% first-order discount), wire a 3-email welcome flow and a 2-email abandoned-cart flow via API, and log opt-in and placed-order rates.
- BLOCKING: Email generates zero revenue on its own until another channel (Amazon, Google Search, Reddit Ads, or organic feeds) sends visitors to the site (INFERENCE).

Rules quoted with links:
- Must follow CAN-SPAM / GDPR consent and unsubscribe rules (covered in `209b_content_and_audience.md`).

Evidence it pays:
- [Alia Popups 2026 Benchmarks](https://www.aliapopups.com/blog/how-to-increase-email-popup-conversion-rates-benchmarks-tactics) reports 6.88% average ecommerce popup capture rate (STATED).
- [Salt Pot Digital 2026 Benchmarks](https://saltpotdigital.com/guides/ecommerce-email-marketing-benchmarks) reports Klaviyo's 2026 automated flow placed order rate of 2.11% across 183,000+ brands (vs 0.16% for campaigns) and Omnisend's 2025 $3.41 revenue per automated email (MEASURED).

How buyers find a new seller:
- They do not; email converts hesitant first-time visitors who arrived from another channel and brings past buyers back for future releases at near-$0 marginal cost (INFERENCE).

Who is already doing this with AI and how crowded:
- Standard across almost all ecommerce stores; inbox noise is high, so short plain-text utility emails outperform bloated promotional blasts (INFERENCE).

What the agent can truly make vs cannot check without a person:
- Agent can write the flows, configure triggers via API, and monitor deliverability metrics. Owner must provide the verified domain, physical address, and ensure no spammy list-buying occurs.

Costs before first dollar and running costs:
- $0/month on free tiers (up to 250 to 500 contacts on most providers) (STATED).

Smallest honest real-world test with fixed pass/fail marks:
- Run alongside Method 2 or Method 3 for 14 to 28 days on the same landing page.
- Pass: >= 5.0% visitor opt-in rate AND >= 2.0% placed-order rate across automated welcome + cart emails after 100+ subscribers.
- Fail: < 2.0% opt-in rate after 300 visitors or zero conversions from 100+ subscribers.

Verdict: TEST (only as a layer on top of a traffic source).

## Ranked list of the cheapest honest ways to learn in two to four weeks whether a product has buyers

Ranked from lowest cash risk and clearest demand signal to highest spend required (all spend ranges are INFERENCE from the measured minimums and CPCs above):

1. Free Google Merchant Center + Microsoft Merchant Center feeds + $0 Shopify Agentic plan (Spend: $0 to $15 for a domain; Timeline: 2 to 4 weeks). Cheapest possible sanity check for indexing and organic search impressions on physical or non-eBook goods, though volume is slow and a zero-click result can mean weak SEO rather than zero demand (INFERENCE).
2. Reddit Ads niche subreddit test with email capture (Spend: $75 to $150 at $5 to $10/day for 14 to 21 days; Timeline: 2 to 3 weeks). Lowest hard paid floor ($5/day) with full API automation and direct access to narrow buyer communities; best for testing a $35+ digital tool, template pack, or specialized niche good (INFERENCE).
3. Amazon Sponsored Products exact-match keyword test (Spend: $140 to $280 at $10/day for 14 to 28 days; Timeline: 2 to 4 weeks). Highest buyer purchase intent (6.9% to 9.8% median CVR) and cleanest pass/fail demand signal if the product can be sold on Amazon (KDP technical guide/workbook or FBA/FBM physical item) (INFERENCE).
4. Google Search exact-match intent test + email capture (Spend: $200 to $350 at $10 to $15/day for 14 to 28 days; Timeline: 2 to 4 weeks). Best off-Amazon test for a $40+ digital product or $75+ physical bundle where people actively search Google for the solution; avoids Meta's steep ~$267/day learning-phase requirement (INFERENCE).
5. Meta Ads small-budget test (Spend: $300 to $600 at $20/day for 15 to 30 days; Timeline: 2 to 4 weeks). Last choice for a small budget because $20/day stays well below Meta's 50-purchases/week learning threshold at the $39.73 median CPA, making small tests noisy unless the product sells for $75+ (INFERENCE).

## One concrete proposal for the lane's best method

Product and channel: One narrow, high-intent technical digital product priced at $49 (example: a ready-to-use Excel/Python financial or compliance toolkit for a specific small-business job, delivering ~85% gross margin or ~$41.65 net per sale) tested via an exact-match Google Search campaign run through the Google Ads API, paired with a free $0-tier email capture + 3-email automated welcome flow and a free Google/Bing Merchant Center feed (for any non-eBook/non-PDF software or bundle listing).

Why this exact setup: At $41.65 gross profit per sale, the product breaks even on Google Search at any CPA up to $41.65 (double StoreYa's $19.00 small-store median CPA), avoiding the mathematical trap of trying to advertise $9 downloads or $25 shirts (INFERENCE). A $200 capped test ($10/day for 20 days) buys ~150 to 170 exact-match clicks at ~$1.18 to $1.30 CPC; if it produces 5+ sales (CPA <= $40) and >= 5% email opt-in, the unit economics are proven before building a full catalog.

## What could not be established (UNKNOWN)

- Exact 2026 ecommerce conversion rate (CVR) and CPA medians for TikTok Ads, Pinterest Ads, and Reddit Ads (the 2026 benchmark reports opened in this session published CPC/CPM and minimums, not verified CVR/CPA medians).
- Exact click and order volume a brand-new, zero-review store can expect in its first 30 days from Google Merchant Center free listings or Microsoft Merchant Center free listings (Google and Microsoft publish no new-store impression guarantees or medians).
- Exact Perplexity Shopping order share or conversion rate in 2026 (CBI Digital's October 2026 review noted no public Perplexity share figures in the Ethercycle or Shero datasets).
- Exact conversion rate benchmarks specifically for cheap ($5 to $15) standalone digital downloads on cold Meta or Google Ads (published 2026 medians aggregate broader ecommerce stores with $74.62+ average order values).
- Exact approval/suspension rate for brand-new solo-agent websites applying to Google Merchant Center in 2026 (known qualitatively as a common friction point, but no official pass-rate statistic is published).
