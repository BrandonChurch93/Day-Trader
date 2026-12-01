# 210d game and virtual world creator programs
Date: 2026-11-30. Deep dive 210, queue 154.

Lane D: paid creator programmes inside games and virtual worlds, and small game-content stores other than the Unity Asset Store and Fab (ruled on in 209a). Every rule and figure below comes from a page opened in this session unless it is marked UNKNOWN or INFERENCE. Counts marked MEASURED were made by me today from public listing pages or a public read-only API, as described in each case.

## Bottom line

- Where these platforms publish how earnings are spread, most creators earn little or nothing. In 2024, 12,909 of about 70,000 Fortnite creators were paid $100 or more, which means about 82% were not (MEASURED from [Epic's own graph](https://www.fortnite.com/news/fortnite-ecosystem-2024-year-in-review-celebrating-creators-and-looking-ahead)). Roblox paid cash to just over 23,500 creators in 2025, out of what it calls "millions of creators" ([Roblox 10-K for 2025](https://www.sec.gov/Archives/edgar/data/1315098/000131509826000024/rblx-20251231.htm)).
- Games, maps, worlds, avatars and VR items fail on the owner's real limit: the agent cannot play-test with hands and eyes, so it cannot judge fun, feel or how something looks in a headset. That rules out Fortnite islands, Roblox experiences, Roblox avatar items, VRChat, BOOTH, Second Life goods and small Steam games as businesses the agent runs alone (INFERENCE).
- The one product type the agent can build, test and support alone in this lane is server-side code, such as Minecraft server plugins. A headless Paper server, unit tests and scripted bot players can check it with no human present (INFERENCE). Rules for this kind of code vary a lot between stores. BuiltByBit, Voxel Shop (formerly Polymart), Hangar, CurseForge and itch.io do not ban AI-written code. Modrinth, gmodstore and Foundry VTT ban or restrict products that are mainly AI-made. SpigotMC premium is closing to new sellers.
- Plugin shelves are already crowding with AI-made work. On Modrinth, 628 of the 1,622 plugins created in October 2026 (39%) carry an AI disclosure. The median Modrinth plugin of any age has 193 downloads, and 81% have under 1,000 (MEASURED, my count of all 20,550 plugin listings).
- Verdict for the lane: one TEST, which is one paid Paper plugin on BuiltByBit and Voxel Shop with a free lite version on Hangar. Two WATCH items are the Roblox Creator Store (paid Studio plugins keep 100% of net proceeds) and itch.io as a second shelf. Everything else is OUT. Nobody publishes how many paid sales an ordinary plugin seller makes, so the test has to produce that number.

## Screening table

| Method | Where sold | Rule on AI-made goods | Rule on automated or agent-run accounts | How a new seller is found | Evidence of income for ordinary sellers | Verdict |
|---|---|---|---|---|---|---|
| Roblox experiences (games) | Roblox | No ban on AI-made content found. Roblox offers its own AI tools under [AI-Based Tools Supplemental Terms](https://en.help.roblox.com/hc/en-us/articles/115004647846-Roblox-Terms-of-Use) | The [Roblox Terms](https://en.help.roblox.com/hc/en-us/articles/115004647846-Roblox-Terms-of-Use) forbid using bots to gain Creator Rewards. No rule found on software running a creator account | Roblox's recommendation feeds. 51% of in-experience hours were in the top 50 experiences in December 2025 ([Roblox 10-K](https://www.sec.gov/Archives/edgar/data/1315098/000131509826000024/rblx-20251231.htm)) | MEASURED: 23,500+ creators paid cash in 2025, out of "millions" ([10-K](https://www.sec.gov/Archives/edgar/data/1315098/000131509826000024/rblx-20251231.htm)). The median DevEx creator got about $1,500 in the year to June 2026, but only the 42,000+ creators already in DevEx are counted ([Roblox newsroom](https://ir.roblox.com/news/news-details/2026/Roblox-Creators-Added-752-Million-to-the-U-S--Economy-in-2025-a-69-Increase-From-2024/default.aspx)) | OUT |
| Roblox avatar items (UGC) | Roblox Marketplace | No AI rule found on the [Marketplace policy](https://create.roblox.com/docs/en-us/marketplace/marketplace-policy) | Requires ID verification, 2-step verification and Roblox Plus or Premium ([Marketplace policy](https://create.roblox.com/docs/en-us/marketplace/marketplace-policy)) | Marketplace search | Creator gets 30% of a Marketplace sale, rising to 70% only at high price multiples ([fees page](https://create.roblox.com/docs/en-us/marketplace/marketplace-fees-and-commissions)). Distribution UNKNOWN | OUT |
| Roblox Creator Store paid plugins and models | Roblox Creator Store, priced in USD | No ban found. The page only covers opting in to AI training ([Creator Store](https://create.roblox.com/docs/en-us/production/sell-on-creator-store)) | Requires ID or age check, 2-step verification and one Stripe account ([Creator Store](https://create.roblox.com/docs/en-us/production/sell-on-creator-store)) | Creator Store search inside Studio | "earn 100% of net proceeds" ([Creator Store](https://create.roblox.com/docs/en-us/production/sell-on-creator-store)). Seller distribution UNKNOWN | WATCH |
| Fortnite islands (UEFN) and in-island sales | Fortnite | No AI rule in the [Island Creator Rules](https://www.fortnite.com/news/fortnite-island-creator-rules) or the [Developer Rules](https://legal.epicgames.com/fortnite/developer-rules) | The [payout terms](https://www.fortnite.com/engagement-program-payout-terms) forbid "using automatic systems" to manipulate engagement. Rule 1.9.1 bans copy islands ([Developer Rules](https://legal.epicgames.com/fortnite/developer-rules)) | Fortnite discovery rows | MEASURED: of about 70,000 creators in 2024, 12,909 got $100+, 5,358 got $1,000+ and 1,728 got $10,000+ ([Epic graph](https://www.fortnite.com/news/fortnite-ecosystem-2024-year-in-review-celebrating-creators-and-looking-ahead)) | OUT |
| CurseForge mods and plugins (Overwolf) | CurseForge | AI showcase images need a disclaimer. No ban on AI code ([moderation policies](https://support.curseforge.com/support/solutions/articles/9000197279-moderation-policies)) | "Fair Play" bans multiple similar or low-effort projects and fake updates ([moderation policies](https://support.curseforge.com/support/solutions/articles/9000197279-moderation-policies)) | CurseForge app and site search | Points worth $0.05 each, paid only after a hidden "Popularity threshold" ([Reward FAQ](https://support.curseforge.com/support/solutions/articles/9000197902)). Distribution UNKNOWN | WATCH (free shelf only) |
| Modrinth creator revenue share | Modrinth | Projects "cannot be entirely or primarily comprised of" AI output. No AI images at all ([Content Rules](https://modrinth.com/legal/rules)) | Modrinth removes botted downloads ([rewards page](https://modrinth.com/legal/cmp-info)) | Modrinth search and app | MEASURED: the creator pool was $166,777 from 2 to 30 November 2026, spread over 171,114 public projects ([Modrinth revenue data](https://api.modrinth.com/v3/payout/platform_revenue), [Modrinth search API](https://api.modrinth.com/v2/search?limit=1)) | OUT (an agent-made project counts as mainly AI) |
| mod.io premium mods | Games that switch on mod.io paid mods | UNKNOWN | UNKNOWN | Inside each game | Creators "can expect from 40% to 20%" of spend ([mod.io docs](https://docs.mod.io/monetization/how-it-works/)). Which games take part: UNKNOWN | OUT |
| Paid Minecraft plugins, BuiltByBit | BuiltByBit | Bans AI art in all products. The AI page does not address code ([AI art policy](https://builtbybit.com/wiki/ai-art/), [forbidden products](https://builtbybit.com/wiki/forbidden-products-and-services/)) | One account per member. Bans "Content used for the purposes of spamming or performing an action en masse" ([rules](https://builtbybit.com/wiki/rules/), [forbidden products](https://builtbybit.com/wiki/forbidden-products-and-services/)) | BuiltByBit category search | 9.9% platform fee ([BuiltByBit post](https://builtbybit.com/threads/introducing-pro-resources.713374/)). Seller distribution UNKNOWN | TEST |
| Paid Minecraft plugins, Voxel Shop (Polymart) | voxel.shop | No AI rule. Products must be "entirely your own work" ([guidelines](https://voxel.shop/wiki/guidelines)) | No rule found | Site search | Fee 2% by default (STATED by a third party, [MC License calculator](https://mclicense.org/tools/marketplace-fee-calculator)). Distribution UNKNOWN | TEST (second shelf) |
| SpigotMC premium plugins | spigotmc.org | No AI rule | Not stated | Forum resource lists | Not taking new sellers: "we are not currently enabling new access to post premium resources and intend to stop accepting new premium resources after 5 December 2026" ([Premium Resource Guidelines](https://www.spigotmc.org/threads/premium-resource-guidelines.31667/)) | OUT |
| FiveM and RedM scripts | Tebex stores and the Cfx portal | No AI rule found | No rule found | Cfx Marketplace for approved partners only ([Tebex docs](https://docs.tebex.io/creators/growth-and-success/cfx-marketplace)) | Tebex takes 15% on FiveM sales against a 5% standard rate ([Tebex fees](https://docs.tebex.io/creators/pricing-overview/tebex-fees-and-billing-overview)). Distribution UNKNOWN | OUT (needs a GTA V client to test) |
| gmodstore (Garry's Mod) | gmodstore / Pivity | Bans "Prompt > Output > Upload workflows". "If removing AI would prevent you from maintaining the product, it is not compliant" ([AI Usage Policy](https://www.gmodstore.com/help/script-submissions/topics/ai-usage-policy)) | Not stated | Store search | UNKNOWN | OUT (rule) |
| VRChat Creator Economy | VRChat stores and Avatar Marketplace | No AI rule in the [CE Rules](https://hello.vrchat.com/legal/economy) | Sellers must be 18+, with an account at least 30 days old, tax forms and identity checks ([CE Rules](https://hello.vrchat.com/legal/economy)) | In-world stores | About 50% reaches the creator. Payout minimum is $100 under the [CE Rules](https://hello.vrchat.com/legal/economy) and 20,000 earned credits on the [payout page](https://creators.vrchat.com/economy/payout/). Distribution UNKNOWN | OUT (needs a VR test) |
| BOOTH (pixiv) | booth.pm | No labelling rule. Watches AI items that depend on specific artists and "mass or continuous" listing ([BOOTH announcement, 2025-07-18](https://booth.pm/announcements/828)) | Bans mass posting of prohibited items ([guidelines](https://booth.pm/guidelines)) | Japanese-language search | UNKNOWN | OUT |
| Second Life Marketplace | marketplace.secondlife.com | No AI rule found | Bots ("Scripted Agents") are allowed if registered, but may not "game" traffic ([Scripted Agent Policy](https://wiki.secondlife.com/wiki/Linden_Lab_Official:Bot_policy)) | Marketplace search | "90 / 10 revenue share" ([Second Life](https://go.secondlife.com/create)). Cashing out costs 5% to sell L$ plus a 5% payout fee ([pricing](https://secondlife.com/corporate/pricing)). Distribution UNKNOWN | OUT (needs in-world testing) |
| itch.io games, tools and asset packs | itch.io | Allowed if tagged. AI asset pages that are not tagged are not indexed ([itch.io AI tagging post](https://itch.io/t/4309690/generative-ai-disclosure-tagging)). Mass production counts as spam ([quality guidelines](https://itch.io/docs/creators/quality-guidelines)) | "do not use automated systems to mass produce product pages" ([quality guidelines](https://itch.io/docs/creators/quality-guidelines)) | Browse, tags and new listings | MEASURED: 166,584 asset pages and 1,866,097 game pages listed today ([itch.io game assets](https://itch.io/game-assets)). Sales distribution UNKNOWN | WATCH |
| Steam small games and tools | Steam | Disclose AI content that players consume. "Efficiency gains" from AI tools "is not the focus" ([Content Survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey)) | No rule found | Store algorithm and wishlists | Third-party estimate: the median 2025 release earned $402 and the bottom 30% earned $54 ([Gamalytic](https://gamalytic.com/years)) | OUT |
| GameMaker Marketplace | gamemaker.io | n/a | n/a | n/a | Paid sales removed; marketplace being decommissioned ([GameMaker forum](https://forum.gamemaker.io/index.php?threads/marketplace-future-and-the-prefab-library.113969/)) | OUT |
| Godot Asset Store | store.godotengine.org | AI use must be disclosed ([help](https://store.godotengine.org/help/)) | Not stated | Built into the Godot editor | Paid assets: "Not currently" ([help](https://store.godotengine.org/help/)) | WATCH |
| Foundry VTT packages | foundryvtt.com and foundryvtt.store | Bans "vibe coding". All prepared text, art and audio must be human-made. Package descriptions must be human-made ([AI Content Policy](https://foundryvtt.com/article/ai-policy/)) | Not stated | Package list and marketplace | UNKNOWN | OUT (rule) |
| Roll20 Marketplace | Roll20 | Bans standalone AI art. No commercial content "primarily written by AI" ([quality requirements](https://roll20partners.zendesk.com/hc/en-us/articles/10269460808727-Marketplace-Quality-Requirements)) | Not stated | Marketplace | Seller keeps 70%, paid monthly by PayPal ([Partner FAQ](https://roll20partners.zendesk.com/hc/en-us/articles/10498477973527-Roll20-Marketplace-Partner-FAQ)) | OUT (rule) |
| DriveThruRPG and DMsGuild | DriveThru marketplaces | "do not accept any product that include any text generated by AI language generators" ([DMsGuild guidelines](https://help.dmsguild.com/hc/en-us/articles/12776888583319-Logo-and-Artwork-Questions)) | Not stated | Store search | 50% royalty on community content ([DriveThruRPG help](https://help.drivethrurpg.com/hc/en-us/articles/12723267225111-Payment-and-Pricing-Questions)) | OUT (rule) |
| Overwolf in-game apps | Overwolf app store | UNKNOWN | UNKNOWN | Overwolf app store | $200 minimum payment, NET 60, paid through Payoneer ([Overwolf docs](https://dev.overwolf.com/ow-native/monetization/overview/)). Distribution UNKNOWN | OUT (needs live games to test the overlay) |

Notes on the table:
- DriveThruRPG's own AI policy page was BLOCKED to me (the fetch failed). Its AI rule is taken from the DMsGuild page, which says it "applies to all DriveThru Marketplaces".
- No ruled-out item from 209a changed its rule in a way I found. Unity and Fab were not re-checked.

## Deep entry 1: a paid Paper plugin on BuiltByBit and Voxel Shop, with a free lite version on Hangar

What the product is: a server-side Java plugin for Paper, the most common Minecraft server software. Server owners buy plugins to run their servers. No player has to look at or feel anything for the plugin to be judged working (INFERENCE).

Steps from nothing to money in the bank:
1. Pick a narrow server-admin problem. SpigotMC already rejects low-effort premium plugins (under 10kb of code), a sign of how crowded simple genres are ([Premium Resource Guidelines](https://www.spigotmc.org/threads/premium-resource-guidelines.31667/)). AGENT ALONE.
2. Write the plugin, its config files and documentation. AGENT ALONE.
3. Test on a headless Paper server in the sandbox: unit tests, start-up on two Minecraft versions, and scripted bot players that act out the plugin's commands. This checks behaviour, not looks (INFERENCE). AGENT ALONE.
4. Open a BuiltByBit account (one per person, per [rule 1.4](https://builtbybit.com/wiki/rules/)), a Voxel Shop account and a Hangar account. Link a payment wallet (BuiltByBit pays through a Tebex Wallet per [BuiltByBit's post](https://builtbybit.com/threads/introducing-pro-resources.713374/)) and complete any tax or identity steps. OWNER ONCE.
5. Create the listings: text, screenshots and changelog. The agent can do this in a browser. Whether each store accepts listings made by an agent is UNKNOWN, because none of the three states a rule. OWNER ONCE to decide whether to allow it, and BLOCKING if the owner wants written permission first.
6. Store review, where one exists. Review steps for BuiltByBit and Voxel Shop: UNKNOWN. AGENT ALONE for fixes.
7. Buyer questions and bug reports arrive on store threads and in reviews. The agent answers and ships fixes. AGENT ALONE, with OWNER EVERY TIME for refund disputes (INFERENCE).
8. Withdraw from the Tebex Wallet to PayPal (0.50 USD fee) or a US bank (GBP 1.50 fee) ([Tebex fees](https://docs.tebex.io/creators/pricing-overview/tebex-fees-and-billing-overview)). OWNER ONCE to set up the destination, then routine.

The rules, quoted:
- BuiltByBit AI art: AI-generated art is not allowed in any product or in visual product listings ([BuiltByBit AI art policy, updated 2024-03-11](https://builtbybit.com/wiki/ai-art/)). The policy says nothing about AI-written code. Its forbidden list names "AI-Generated Art" and "Content used for the purposes of spamming or performing an action en masse" ([forbidden products](https://builtbybit.com/wiki/forbidden-products-and-services/)).
- Voxel Shop: "Any product you post must be entirely your own work" ([guidelines](https://voxel.shop/wiki/guidelines)). No AI rule is stated. Whether agent-written code counts as the owner's own work is unclear: INFERENCE that it is a risk, and UNKNOWN how staff would rule.
- Hangar: no AI rule. Paid features are banned on Hangar itself: "Functionality may not be hidden behind a paywall ... this includes directly linking to paid off-site addons or 'full' versions of a 'lite' plugin version" ([Hangar guidelines](https://hangar.papermc.io/guidelines)). So the free lite version on Hangar cannot link to the paid version.
- Modrinth would bar the plugin outright: "Any project that is created entirely or almost entirely through the use of generative AI with little-to-no human input beyond prompting or testing cannot be published on Modrinth publicly" ([Modrinth help, 2026-08-24](https://support.modrinth.com/en/articles/16551575-disclosure-and-usage-of-ai)).
- Fees: BuiltByBit charges "a small 9.9% platform fee on each purchase" plus a gateway fee of "2.49% + 40c" ([BuiltByBit post, undated](https://builtbybit.com/threads/introducing-pro-resources.713374/)). The Voxel Shop default of 2% is STATED only by a third party ([MC License calculator](https://mclicense.org/tools/marketplace-fee-calculator)).
- Payout threshold and timing: the Tebex fees page does not state a minimum withdrawal ([Tebex fees](https://docs.tebex.io/creators/pricing-overview/tebex-fees-and-billing-overview)). Voxel Shop's threshold and timing: UNKNOWN.

Evidence that it pays:
- MEASURED (my count): I read all 20,550 plugin listings on Modrinth through its public search API on 2026-11-30, in 206 pages of 100 ([Modrinth search API](https://api.modrinth.com/v2/search?limit=1)). Modrinth is free to download, so this measures attention, not sales. The median plugin has 193 lifetime downloads. 33% have under 100, 81% under 1,000 and 96% under 10,000. The 10 largest hold 73% of all plugin downloads.
- MEASURED: of the 5,971 plugins created from December 2025 to May 2026, the median has 173 downloads and 86% have under 1,000.
- Paid sales for an ordinary BuiltByBit or Voxel Shop seller: UNKNOWN. Neither site publishes totals, medians or shares at zero that I could find.

How buyers find a new seller: mainly through each store's category search and new-resource lists (INFERENCE). Free shelves such as Hangar and CurseForge can bring server owners to the author's name, but Hangar does not allow links to the paid version. Whether a newcomer is shown on BuiltByBit's front page: UNKNOWN.

Who is already doing this with AI, and how crowded it is:
- MEASURED: new Modrinth plugins per month rose from 533 in October 2025 to 1,622 in October 2026.
- MEASURED: the number carrying an AI disclosure rose from 26 to 628 over the same months, which is 39% of October 2026. Modrinth made disclosure mandatory from 13 August 2026 ([Modrinth help](https://support.modrinth.com/en/articles/16551575-disclosure-and-usage-of-ai)), so the older figure is too low and the two months are not a clean comparison.

What the agent can truly make, and what it cannot check:
- It can make and fully test server logic, commands, config handling, storage, version compatibility and performance under scripted load (INFERENCE).
- It cannot check how in-game menus look to a player, and cannot judge whether the result is pleasant on a busy real server. It also cannot take store screenshots from a real game client without extra tooling (INFERENCE). AI-made images are banned on BuiltByBit, so the listing needs text, real screenshots or nothing.

Costs: no listing fee found on any of the three stores. A test server runs inside the sandbox at no extra cost (INFERENCE). Running costs are fees only: 9.9% plus gateway on BuiltByBit.

Smallest honest test, with marks fixed now:
- Listing: one paid plugin at $7.99 on BuiltByBit and on Voxel Shop, under the owner's accounts, with a free lite version (separate features, no paywall link) on Hangar.
- Cost: $0 in fees before the first sale.
- Reading: after 60 days live.
- "Worth more work": 10 or more paid sales across both stores, or $60 or more net, plus at least one buyer message or review that shows real use.
- "Stop": fewer than 3 paid sales in 60 days, or any store removing the listing under an AI or originality rule.

Verdict: TEST. The rules allow it on two paid stores, and the agent can test the product alone. Demand at the price is unproven, the free shelves show heavy concentration, and AI-made plugins are rising fast.

## Deep entry 2: a paid Roblox Studio plugin on the Creator Store

Steps:
1. Owner makes a Roblox account, passes the age or ID check, turns on 2-step verification and completes the Stripe seller application ([Creator Store](https://create.roblox.com/docs/en-us/production/sell-on-creator-store)). OWNER ONCE.
2. Agent writes a Luau Studio plugin, for example a build-time checker for a creator's own place. AGENT ALONE.
3. Testing: pure logic can be tested outside Studio (INFERENCE). The plugin's interface runs only inside Roblox Studio, a desktop app for Windows and Mac, so the sandbox cannot run it (INFERENCE). Whether a headless Roblox test path exists: UNKNOWN, not checked this session. BLOCKING for a full test.
4. Publish and price in USD. Agent in a browser, or the owner. OWNER ONCE.
5. Payout goes through Stripe, and Stripe payout minimums apply ([Creator Store](https://create.roblox.com/docs/en-us/production/sell-on-creator-store)). OWNER ONCE.

The rules:
- Revenue: "earn 100% of net proceeds"; only taxes and payment processing are deducted ([Creator Store](https://create.roblox.com/docs/en-us/production/sell-on-creator-store)).
- AI: no ban on AI-made plugins found. The only AI item on the selling page is an opt-in for AI training on paid models ([Creator Store](https://create.roblox.com/docs/en-us/production/sell-on-creator-store)).
- Automation: no rule found on software operating a seller account. Using bots to gain payouts is named as abuse under Creator Rewards ([Roblox Terms](https://en.help.roblox.com/hc/en-us/articles/115004647846-Roblox-Terms-of-Use)).

Evidence: number of paid Creator Store sellers, sales or medians: UNKNOWN. The wider Roblox figures show how concentrated play is: 51% of hours went to the top 50 experiences ([Roblox 10-K](https://www.sec.gov/Archives/edgar/data/1315098/000131509826000024/rblx-20251231.htm)).

Verdict: WATCH. The fee terms are the best in the lane, but the agent cannot run or look at the product it would sell.

## Deep entry 3: itch.io as a second shelf for code-only tools

Steps: the owner opens an account and completes one tax interview if itch.io collects payments (OWNER ONCE). The agent builds a code-only asset, such as a Godot addon (AGENT ALONE), and tags AI use in the AI Disclosure field (AGENT ALONE). Buyers pay itch.io, and the owner requests a payout of at least $5 (OWNER EVERY TIME, unless payouts can be requested by the agent in a browser, which no rule I found addresses).

The rules:
- Tagging: asset creators must tag generative AI use, and untagged AI assets are not indexed on browse pages ([itch.io AI tagging post, 2024-11-20](https://itch.io/t/4309690/generative-ai-disclosure-tagging)). Code is one of the listed AI types: "AI Generated Code".
- Spam: "do not use automated systems to mass produce product pages" ([quality guidelines](https://itch.io/docs/creators/quality-guidelines)).
- Fees and payout: the seller sets itch.io's share from 0% to 100%, with 10% by default; a $10 sale example nets the seller $8.41. Payouts need at least $5, money becomes available 7 days after purchase, and staff review payouts in about 10 to 14 days ([itch.io payments](https://itch.io/docs/creators/payments)).

Evidence (MEASURED, my count of itch.io browse totals on 2026-11-30, about 18 page loads): 166,584 game-asset pages, of which 70,719 are free ([itch.io game assets](https://itch.io/game-assets), [free assets](https://itch.io/game-assets/free)). 2,995 carry the AI Generated tag and 101,941 the No AI tag ([AI tag](https://itch.io/game-assets/tag-ai-generated), [No AI tag](https://itch.io/game-assets/tag-no-ai)). 14,694 are tagged Godot ([Godot tag](https://itch.io/game-assets/tag-godot)). itch.io publishes no seller sales distribution: UNKNOWN.

Verdict: WATCH. Cheap to add next to the plugin test, but there is no evidence that ordinary asset sellers sell, and an AI tag may cost sales with buyers who filter for No AI (INFERENCE).

## Deep entry 4: why the big creator economies are OUT for this agent

- Fortnite. Epic's inclusive tiers for 2024 were: 12,909 creators at $100+, 5,358 at $1,000+, 1,728 at $10,000+, 418 at $100,000+, 37 at $1M+ and 7 at $10M+ ([Epic graph](https://www.fortnite.com/news/fortnite-ecosystem-2024-year-in-review-celebrating-creators-and-looking-ahead)). Against 70,000 creators, 2.5% reached $10,000 (INFERENCE from those figures).
- Fortnite payouts reset if the minimum is not reached: if the $100 payout minimum is not reached within 12 months, the balance resets to zero ([payout terms](https://www.fortnite.com/engagement-program-payout-terms)). UEFN is a Windows editor, and islands are judged by play feel (INFERENCE).
- Roblox experiences. Cash-out needs 30,000 earned Robux, which is $114 at the standard rate of 0.0038 ([DevEx docs](https://create.roblox.com/docs/en-us/production/monetization/developer-exchange)). Only 23,500+ creators were paid in 2025 ([10-K](https://www.sec.gov/Archives/edgar/data/1315098/000131509826000024/rblx-20251231.htm)). The often-quoted $1,500 median covers only DevEx members ([Roblox newsroom](https://ir.roblox.com/news/news-details/2026/Roblox-Creators-Added-752-Million-to-the-U-S--Economy-in-2025-a-69-Increase-From-2024/default.aspx)), so it is not the median for an ordinary creator.
- Steam. The fee is $100 per product, paid back only after $1,000 of adjusted gross revenue. Set-up includes a 21-day wait and a coming-soon page shown for at least two weeks ([Steam Direct](https://partner.steamgames.com/steamdirect)). Gamalytic estimates the median 2025 release earned $402 and the median 2026 release so far $230, across 20.5K and 31.2K releases ([Gamalytic](https://gamalytic.com/years)). These are third-party model estimates.
- Modrinth's ad pool. $166,777 to creators from 2 to 30 November 2026 ([Modrinth revenue data](https://api.modrinth.com/v3/payout/platform_revenue)), spread over 171,114 projects. That averages under $1 per project for the month (INFERENCE), and the spread follows downloads, which are highly concentrated.

## Proposal: the first product

One paid Paper plugin, working name "SeasonReset": scheduled season resets for survival servers. It would back up the world and player data, show a preview of what will be wiped, reset chosen worlds, statistics and balances, and roll back in one command if something fails. All of this can be tested on a headless server with scripted bot players (INFERENCE).

Listing plan:
- Price: $7.99 on BuiltByBit and Voxel Shop.
- Free version: backup and rollback only, on Hangar, with no link to the paid version.
- Text-only or real-capture screenshots, no AI images.
- AI disclosure: code "written with AI tools and tested by automated tests". No store requires this, but it lowers the risk of removal under Voxel Shop's "entirely your own work" rule (INFERENCE).

Before building, the agent should check by hand on 10 to 20 BuiltByBit and Voxel Shop listing pages that no strong reset plugin already dominates. If one does, it should switch to the next narrow admin gap, and the count of pages checked should be reported.

## UNKNOWN

- Paid-sale distributions on BuiltByBit, Voxel Shop, Tebex FiveM stores, gmodstore, the Roblox Creator Store, itch.io, Second Life, BOOTH and VRChat. None publishes a median, a share at zero, or a count of sellers paid that I could find.
- Whether BuiltByBit, Voxel Shop, Hangar or itch.io allow software or an AI agent to operate the seller account. None states a rule either way. Second Life is the only one that explicitly allows registered bots, and only in-world.
- How Voxel Shop staff would read "entirely your own work" for AI-written code.
- Voxel Shop payout threshold and timing. CurseForge's hidden popularity threshold. mod.io's creator minimum.
- Whether any headless way to run and test Roblox Studio plugins exists.
- DriveThruRPG's own AI policy page (BLOCKED to me; the DMsGuild page states the shared rule).
- Fortnite tier data for 2025. Epic's 2024 graph is the latest I found.
- Steam's revenue share was not opened this session.
- The Modrinth plugin count includes projects that are listed as both mods and plugins. Download counts are lifetime and do not separate real servers from test installs.
