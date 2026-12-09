# Webtzm for Claude Code

Connect Claude Code to your Webtzm workspace. Webtzm sends the answers from a form on any website to your Google Sheet, and
this plugin lets you set that up, and build a small site around it, by asking Claude.

## What it does

- **Put a form on a website.** Ask Claude to create a form, name its questions, and give you the HTML to paste into your page,
  or to add a form you already have to a page in your project.
- **Keep an eye on delivery.** List your forms, see where each delivery stands, allow a website whose submissions Webtzm is
  holding, hand a stopped delivery back to delivery, and pause or resume a form.
- **Build a small site.** Claude can write a site in plain HTML, CSS and JavaScript with your forms built in, check it the way
  publishing would, show you a private preview and publish it at its own Webtzm address. It publishes only after you have
  seen the preview and said yes. Publishing is part of Pro; on Free a site stays a private draft.

Claude cannot read what people submitted (delivery activity shows status only), cannot delete forms, manage billing or connect
or disconnect Google, and never receives a key, a link or a password.

## Install

In Claude Code:

```
/plugin marketplace add webtzm/webtzm-plugin
/plugin install webtzm@webtzm
```

## Sign in

1. Run `/mcp`, choose **webtzm** and sign in with Google.
2. On the consent page, choose one Webtzm workspace and choose **View only** or **View and make changes**. View only lets
   Claude read your forms and delivery status; changing anything needs View and make changes.
3. Try: "List my Webtzm forms and show their delivery status."

The plugin holds no credentials. Every call is checked against the workspace you chose, and **Disconnect** in Webtzm ends access
at once. A form needs your Google account connected in Webtzm; until then a new form keeps its text answers in your Webtzm
Inbox, which you read in the Webtzm console.

## Skills

| Skill | What it does |
| --- | --- |
| `webtzm:add-webtzm-form` | Adds one of your Webtzm forms to a page in your project, keeping the markup that delivers submissions and checking that the page's website is allowed. |
| `webtzm:build-webtzm-site` | Plans, writes, checks and previews a small Webtzm site, and publishes it when you say yes. It can also change a site that already exists, keeping your words. |

## More

- Documentation: https://webtzm.com/docs/ai-assistants
- Terms: https://webtzm.com/terms
- Privacy policy: https://webtzm.com/privacy
- Support: support@webtzm.com
- Licence: proprietary; see [LICENSE](LICENSE). You may install and use the plugin with the Webtzm service.
