# MRPeasy

Ask questions about your [MRPeasy](https://www.mrpeasy.com) account in plain language: which customer
orders are late, what is running low in stock, which manufacturing orders are in progress, what is
still waiting on a purchase order. The plugin connects your AI assistant to MRPeasy's own MCP server
and adds a skill that teaches the model how to read MRPeasy data.

## What it can answer

- **Sales:** customer orders, their lines, shipments and invoices; customers and their history.
- **Inventory:** stock levels, items below their reorder point (critical on-hand), lots, serial numbers, stock movements,
  sites and storage locations.
- **Purchasing:** purchase orders, expected deliveries, vendor bills, vendors and vendor performance.
- **Production:** manufacturing orders and their status, bills of materials, routings and workstations.
- **Reports:** sales, production and vendor statistics, and accounting ledgers.

Access is **read-only**. The plugin cannot create, change or delete anything in MRPeasy.

## Requirements

- An MRPeasy account. You sign in with it the first time the plugin connects; no API keys are needed.
- The plugin sees only what your MRPeasy user rights allow, so two users of the same company can get
  different answers. Ask your MRPeasy administrator if an area you need is missing.

## Install

**Claude Code**

```
/plugin marketplace add mrpeasycom/ai-plugins
/plugin install mrpeasy@mrpeasy
```

**Codex**

```
codex plugin marketplace add mrpeasycom/ai-plugins
codex plugin add mrpeasy@mrpeasy
```

**Claude apps and ChatGPT:** install MRPeasy from the app's plugin directory, then connect it and sign
in with your MRPeasy account.

**Antigravity:** install MRPeasy from the Marketplace (Customizations → Marketplace in the app, or `/plugin` in
the CLI), then sign in with your MRPeasy account when it connects.

## Example questions

- Which customer orders are late or due this week?
- Which items are on the critical on-hand list?
- Which manufacturing orders are not finished yet?
- Which purchase orders are still waiting for delivery?

## Privacy and support

The plugin sends your questions' tool calls to MRPeasy at `app.mrpeasy.com` and returns the results to
your AI assistant. See the [MRPeasy privacy policy](https://www.mrpeasy.com/privacy-policy/) and
[terms](https://www.mrpeasy.com/terms/). An MRPeasy administrator can see and revoke connected AI apps
in MRPeasy.

Questions or problems: [contact MRPeasy](https://www.mrpeasy.com/contact-us/) or write to
hello@mrpeasy.com.

## License

[MIT](LICENSE)
