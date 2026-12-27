---
name: brandtrends-brief
description: Use when the user asks about a brand's popularity, awareness, purchase intent, fans, audience, competitors or licensing potential, or wants a brand brief or comparison backed by BrandTrends survey figures. Calls the BrandTrends tools in the right order and writes a sourced, plain-language answer.
---

# BrandTrends brief

Answer brand questions with figures from the BrandTrends survey, through the
`brandtrends` MCP tools of this plugin. If those tools are not available, ask
the user to connect the plugin's BrandTrends connector and sign in.

## Which tool to call

1. `brandtrends_search_brand` to turn a brand name into a `brand_id`.
2. `brandtrends_get_access` for the waves (survey periods), countries and
   groups (gender × age band) the user's subscription covers. Use the latest
   wave in scope unless the user names one.
3. Then, for figures:
   - one brand: `brandtrends_brand_popularity`;
   - 2 to 5 brands side by side: `brandtrends_compare_brands`;
   - the best-known brands in a country: `brandtrends_top_brands`
     (categories from `brandtrends_list_categories`);
   - one brand over time: `brandtrends_trend_over_waves`;
   - in which product categories people want the brand:
     `brandtrends_purchase_by_category`;
   - the other brands its audience also wants to buy or also likes:
     `brandtrends_also_want_to_buy`, `brandtrends_also_fan_of`;
   - who owns it, where it comes from: `brandtrends_brand_profile`.
4. Global Pulse, a **paid option** (the brands children name on their own,
   per sector; not the same measure as awareness): start with
   `brandtrends_gp_options`, then `brandtrends_gp_top_brands`,
   `brandtrends_gp_brand_reach`, `brandtrends_gp_trend`,
   `brandtrends_gp_gender_split` and the other `brandtrends_gp_*` tools.
   `brandtrends_get_access` lists the user's `paid_options` (`null` means the
   lookup is temporarily unavailable: retry). If a tool answers
   `report_not_purchased`, do not try other ways to get the figures: relay the
   message, the steps and the link to the user in plain words. Never quote a price.
   Children's habits (pocket money, reading, adverts and influencers, parents'
   shopping, play, digital, media, superheroes, Christmas presents, and
   children's daily routine (time use)): the `brandtrends_kids_*` tools, paid
   options; check `paid_options` first.
5. LicenseSelector (`brandtrends_ls_*`, listed only for people who have it):
   which brands to license for a brief (`brandtrends_ls_find_three_brands`,
   `brandtrends_ls_rank_brands`), how one brand fits
   (`brandtrends_ls_score_brand`, `brandtrends_ls_improve_match`,
   `brandtrends_ls_similar_brands`), or which product categories suit a brand
   (`brandtrends_ls_category_opportunities`). Each costs a flat fee plus the
   brand slices returned: call with `dry_run` first and tell the user the
   price. A first run can take about a minute; after a timeout, call again
   with the same input (no second fee). The scores are estimates for a
   choice, never survey percentages.
6. `brandtrends_methodology` when a definition is needed.

## Rules for the answer

- Quote figures exactly as returned. Never recompute, average, extrapolate
  or estimate them.
- A `null` figure is *not available*: say so and give the reason (too few
  people surveyed, no data, not in the subscription). Never guess it.
- Data tools buy brand slices (one brand × wave × country × age band) with
  credits from the company's balance, once: a slice bought or in the contract
  is free for good. Every result carries `credits` (`cost`, `balance`,
  `slices_bought`). If a tool fails with `insufficient_credits`,
  tell the user the company has run out of credits and must top them up in
  BrandTrends Intelligence (Account → API key). Do not retry it. Global Pulse
  and Kid Consumer tools cost no credits.
- Long rankings (`brandtrends_top_brands`, `brandtrends_favourites`) come one
  page at a time: fetch the next page with `offset` = the result's
  `next_offset`, only when the user needs it. Before a page that may buy
  many slices, price it with `dry_run: true`, tell the user the cost, and
  pass `max_credits` so it cannot spend more. On `credit_limit_exceeded`,
  tell the user what it would cost; do not raise the cap on your own. With
  `limit_source: company`, the company's own limit per call refused it:
  only its managers can raise it (Account → API key); suggest a smaller
  page (`n`) instead.
- Write for a non-specialist. Say what each figure means in everyday words
  first, using the `how_to_read` text of the result, and give the KPI name
  only in brackets. Never leave BPI, NPS, base, cell or wave unexplained.
  Write "spring 2026 survey", not "202604".
- End with a source note that copies the `citation` of every result used
  (survey period, country, group, number of people surveyed). A bare
  "Source: BrandTrends" is not enough.
- The data is for the subscriber's use. Selected figures may go in their own
  presentations to business partners, with BrandTrends credited; publishing
  or redistributing the data needs BrandTrends' written agreement.

## A brief on a brand

When asked for a brief, use this outline and keep it to one page:

1. **Who it is**: owner, category, origin (`brandtrends_brand_profile`).
2. **How well it is known and liked today**: the main figures for the
   group asked about, compared with one or two rivals if useful.
3. **Trend**: the last waves (`brandtrends_trend_over_waves`).
4. **Demand**: the product categories where people want it, and the brands
   its audience also wants.
5. **Takeaways**: two or three sentences, drawn only from the figures above.
6. **Sources**: every `citation`.
