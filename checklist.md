# What a finished site meets

- Fill every {{…}} with real, specific words for this business in the language of its customers (lang attribute too); no placeholder or lorem ipsum may remain.
- Never invent facts: ratings, years, prices, reviews, addresses, phone numbers and hours come from the person or from the workspace (whoami, list_products, get_page). Ask for what is missing, or remove that element or section.
- Start from the template and `theme`: set the :root colors and the fonts link from it, or from the business’s own brand (logo colors, fonts, current site) when it has one. Then restyle freely (CSS, layout, order of sections) to fit the business; it is a starting point, not a limit. Keep it responsive, fast and readable (body text contrast at least 4.5:1). Remove sections the business has nothing for (reviews without real reviews, gallery without photos).
- Use 4 to 7 photos: the person’s own if they have them, else the best matches from `photos` (alt text describes each). Keep the “Photos: Unsplash” credit when using them.
- How customers order, book or ask is the person’s choice: use order.channels. When they haven’t said (order.chosen is false), ask them (WhatsApp, text message, call, order online, a form or email) instead of assuming WhatsApp; the suggestion is only a starting point for their country.
- One main action (theme.main_action through the first channel), the same in the header, the hero and the mobile bar, with a link that works; the second channel is the hero’s second button and the contact list.
- The contact form keeps data-zixip-form, the input names (name, email, phone, message; city, company or address fill the contact profile) and the two scripts at the end.
- Hours, address or service area, and the map link (URL-encoded address) are the real ones.
- Title, description and og:image name the business, what it does and where.
- Choose the favicon (the icon in the browser tab and on home screens): the business’s logo when it has one (deploy it with the site, e.g. favicon.png, and point <link rel="icon"> at it), else the emoji that best says what it does (`favicon.emoji` is a starting point: pick a better one for this business), or its initials on the brand color. Never leave {{favicon emoji}} in.
- Then deploy_site (one call, the whole index.html), give the person the site address, and offer a custom domain and a short link for their bio and QR codes.
