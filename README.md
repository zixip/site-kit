<p align="center">
  <a href="https://zixip.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zixip/plugins/main/assets/logo-dark.svg">
      <img src="https://raw.githubusercontent.com/zixip/plugins/main/assets/logo.svg" alt="Zixip" height="40">
    </picture>
  </a>
</p>

<h1 align="center">Zixip site kit</h1>

<p align="center">Small-business websites that look designed, built by your AI app.<br>A responsive template, a theme for each kind of business, free photos and the checklist a finished site meets.</p>

This is what [Zixip](https://zixip.com) gives Claude, ChatGPT, Gemini and Cursor when someone asks
for a website for their business (the `site_kit` tool of the Zixip MCP server). It's plain HTML
and CSS with no build step, so any AI app, agent or person can use it. The contact form sends to
Zixip's CRM (`data-zixip-form`); hosted elsewhere, point it at your own form handler.

## What's inside

| File                    |                                                                                                                                                                                                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `template.html`         | One responsive page: header, hero with photo, services, about, gallery, reviews, hours and location, FAQ, a contact form, footer and a mobile action bar. Every visual choice comes from the CSS custom properties at the top. `{{…}}` marks what to fill in. |
| `kits/<kind>.json`      | Per kind of business: colors, a Google Fonts pairing, the main action, the sections that matter in order, notes, a favicon emoji, free photos that load and suggested order channels.                                                                         |
| `kits/index.json`       | Every kind, for picking one.                                                                                                                                                                                                                                  |
| `checklist.md`          | What a finished site meets: real words, no invented facts, readable contrast, one main action, working links.                                                                                                                                                 |
| `skills/zixip-site-kit` | An agent skill: `npx skills add zixip/site-kit`.                                                                                                                                                                                                              |

## Use it

Give your AI app `template.html`, the kit for the business and `checklist.md`, and describe the
business: what it does, where, its hours and how customers reach it. Or install the skill:

```bash
npx skills add zixip/site-kit
```

## Publish it with Zixip

Connect Zixip to your AI app ([Claude](https://zixip.com/claude/),
[ChatGPT](https://zixip.com/chatgpt/), [Gemini](https://zixip.com/gemini/),
[Cursor](https://zixip.com/cursor/) or [any MCP app](https://zixip.com/mcp/)) and ask it to build
the site: it uses this kit and puts the site live at `https://{slug}.zixip.app` in one call, with
the contact form sending leads to your CRM, visit stats, a short link and a QR code. Free to try.

## License

The template, themes and checklist are MIT © Zixip. The photos are from
[Unsplash](https://unsplash.com/license) (free to use; each one lists its photographer and page,
and a credit is appreciated).
