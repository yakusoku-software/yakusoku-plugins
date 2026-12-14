# Yakusoku plugins

Connect an AI assistant to [Yakusoku](https://yakusoku.com.au) and plan a wedding in conversation: guests and RSVPs, seating, menu, budget, tasks, calendar, vendors, photos, the gift registry and messages. Vendors manage their listings, bookings, invoices and questionnaires.

Every plugin here connects to Yakusoku's remote MCP server, `https://yakusoku.com.au/api/mcp`. You sign in to Yakusoku and choose what the assistant can do. Requires a Yakusoku account; disconnect at any time from Settings → AI assistants in Yakusoku.

| Assistant | Install |
| --- | --- |
| Claude Code | `/plugin marketplace add yakusoku-software/yakusoku-plugins`, then `/plugin install yakusoku@yakusoku`, then `/mcp` to sign in |
| Cursor | The Cursor marketplace, or **Add to Cursor** in Yakusoku's Settings → AI assistants |
| Gemini CLI | `gemini extensions install https://github.com/yakusoku-software/yakusoku-plugins` |
| Antigravity | `agy plugin install https://github.com/yakusoku-software/yakusoku-plugins` |
| Any MCP client | Add `https://yakusoku.com.au/api/mcp` as a remote (streamable HTTP) server |

Guide: https://yakusoku.com.au/guides/connect-ai-assistant-to-yakusoku

The files are MIT licensed (`LICENSE`). The Yakusoku name and logo are trademarks of Yakusoku Software and are not covered by that license.

This repository is generated from Yakusoku's main repository; changes made here are overwritten. Report problems at https://yakusoku.com.au/contact.

## What the tools can do

Most tools read or edit your own planning data. These ones reach other people, publish something, delete, touch money or change who has access:

- **Send email or messages to other people:** `send_message` (replies in a Yakusoku message thread, or starts one); `send_guest_invitations` (emails RSVP invitations, invite-code reminders or RSVP reminders to guests); `send_questionnaire` (emails a vendor's questionnaire, or a reminder, to a booked couple); `manage_members` (emails an invitation to a new collaborator or vendor); `manage_support_tickets` (opens a support ticket or replies to one, which emails you a confirmation and notifies the Yakusoku team).
- **Publish:** `update_rsvp_settings` can turn the couple's RSVP website on or off for guests; `manage_vendor_business` can set a vendor's listing to published, so it can appear in the public vendor directory.
- **Delete:** `delete_guests`, `delete_budget_items`, `delete_calendar_items`, `delete_documents`, `delete_gift_items`, `delete_menu_items`, `delete_photos`, `delete_seating_tables`, `delete_tasks`, `delete_vendor_contacts`, `delete_vendor_items` and `delete_vision_boards` delete what they name. `remove_members` removes people from a wedding and cancels pending invitations. Deleted items cannot be restored from the assistant.
- **Money:** no tool takes a payment, charges a card, sends an invoice or pays anything out. `manage_budget` and `import_expenses` record the couple's own budget figures; `manage_vendor_business` writes a vendor's bookings and invoice records without sending them; `manage_gift_registry` edits gift registry settings and items. Payments, payouts and billing stay in the Yakusoku app.
- **Change access:** `manage_members` invites collaborators or vendors and changes what a member can see or edit; `remove_members` takes access away; `update_my_account` accepts or declines an invitation to someone else's wedding. No tool changes which permissions the AI connection itself holds.

### Safeguards

- **You choose the permissions.** When you connect, Yakusoku asks you which areas the assistant may read or change, and which weddings it covers. Sending messages, emailing guests, sending vendor questionnaires, managing members and creating weddings are each a separate permission you can leave off.
- **Bulk changes are previewed first.** Guest, task and expense imports, and invitation sends, take a preview step that lists exactly what will change or who will be emailed.
- **The skill asks before acting.** The `wedding-planning` skill (in the Claude Code and Cursor plugins) tells the assistant to confirm the wording and recipients with you before it emails or messages anyone, and to name what will be deleted and wait for your yes before any delete.
- **Changes are recorded.** Most changes to a wedding's planning data (guests, budget, tasks, calendar and more) appear in its activity history, labelled with the assistant that made them.
- **Disconnect at any time** from Settings → AI assistants in Yakusoku.
