---
name: zixip-site-kit
description: Build a small business's website that looks designed, from the Zixip site kit (a responsive template, a theme per kind of business, free photos and a checklist). Use when the person wants a website for their bakery, salon, plumbing company, clinic or other local business.
---

# Zixip site kit

1. Pick the kit for the business in `kits/`: restaurant, cafe, bakery, florist, shop, beauty,
   health, home_services, professional, coach, real_estate, events, agency, nonprofit or creator
   (`kits/index.json` lists them).
2. Start from `template.html`. Set the `:root` colors and the fonts link from the kit's `theme`,
   or from the business's own brand when it has one.
3. Follow `checklist.md`: fill every `{{…}}` with real words for this business, never invent
   facts (prices, reviews, hours, phone numbers come from the person), use 4 to 7 photos from the
   kit or the person's own, remove sections the business has nothing for, keep one main action.
4. Ask how customers order, book or ask (WhatsApp, text message, call, online, a form or email)
   instead of assuming; the kit's `order` is only a suggestion for the country.
5. Publish it. With the Zixip MCP server connected (`https://app.zixip.com/api/mcp`), call
   `deploy_site` with the finished `index.html`: the site goes live at `https://{slug}.zixip.app`
   with its contact form wired to the CRM. Anywhere else, the page is plain HTML and CSS: point the
   form at your own handler, since `data-zixip-form` and `/_zixip/sdk.js` only work on Zixip.
