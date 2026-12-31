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

- **Send email or messages to other people:** `send_message` (replies in a Yakusoku message thread, or starts one); `send_guest_invitations` (emails RSVP invitations, invite-code reminders or RSVP reminders to guests); `send_questionnaire` (emails a vendor's questionnaire, or a reminder, to a booked couple); `answer_vendor_questionnaire` (submits the couple's answers and emails the vendor); `manage_members` (emails an invitation to a new collaborator or vendor); `manage_support_tickets` (opens a support ticket or replies to one, which emails you a confirmation and notifies the Yakusoku team). `manage_message_threads` sends no message, but the others in a thread see its reactions, read receipts, new subject, pin and archive.
- **Publish or share:** `update_rsvp_settings` turns the couple's RSVP website on or off, sets how guests open it (their code, or finding their invitation by name) and which other sites may show its form; `manage_gift_registry` puts the gift registry online or takes it offline; `manage_photos` sets whether guests can see, add and download photos, turns the guestbook on or off, and shows or hides single photos and guestbook messages; `manage_vision` turns the vision board's share link on or off; `update_documents` can share a document with the wedding's vendors; `manage_song_playlist` updates the couple's linked Spotify playlist; `manage_vendor_business` can publish a vendor's listing, so it can appear in the public vendor directory, and link a booking to a wedding the vendor works on.
- **Delete:** `delete_guests`, `delete_budget_items`, `delete_calendar_items`, `delete_documents`, `delete_gift_items`, `delete_menu_items`, `delete_photos`, `delete_seating_tables`, `delete_tasks`, `delete_vendor_contacts`, `delete_vendor_items` and `delete_vision_boards` delete what they name; of a vendor's invoices, only drafts. `delete_vendor_items` also cancels a questionnaire still waiting for answers. `update_guests` replaces a guest's whole party list, so anyone left out of it goes, with their answers. Some edits overwrite what was there: `manage_seating` unseats whoever holds a seat it gives to somebody else, `manage_budget` replaces figures, `manage_vendor_contacts` drops comparison criteria, with their scores, that a new list leaves out, `manage_vision` replaces a pin's tags, and `update_rsvp_settings` replaces the RSVP website's form and translations. `remove_members` removes people from a wedding and cancels pending invitations. Deleted items cannot be restored from the assistant.
- **Money:** no tool takes a payment, charges a card, sends an invoice or pays anything out. `manage_budget` and `import_expenses` record the couple's own budget figures; `manage_vendor_business` writes a vendor's bookings and invoice records without sending them; `manage_gift_registry` edits gift registry settings and items, among them whether the guest or the couple bears the gift fee; `create_wedding` can start a planner's free trial. Payments, payouts and billing stay in the Yakusoku app.
- **Change access:** `manage_members` invites collaborators or vendors and changes what a member can see or edit; `remove_members` takes access away; `update_my_account` accepts or declines an invitation to someone else's wedding; `create_wedding` adds the wedding it creates to the AI connection. No tool changes which permissions the connection itself holds.

### Safeguards

- **You choose the permissions.** When you connect, Yakusoku asks you which areas the assistant may read or change, and which weddings it covers. Sending messages, emailing guests, sending or answering vendor questionnaires, managing members and creating weddings are each a separate permission you can leave off.
- **Bulk changes are previewed first.** Guest, task and expense imports, and invitation sends, take a preview step that lists exactly what will change or who will be emailed.
- **The skill asks before acting.** The `wedding-planning` skill (in the Claude Code and Cursor plugins) tells the assistant to confirm the wording and recipients with you before it emails or messages anyone, and to name what will be deleted and wait for your yes before any delete.
- **Changes are recorded.** Most changes to a wedding's planning data (guests, budget, tasks, calendar and more) appear in its activity history, labelled with the assistant that made them.
- **Disconnect at any time** from Settings → AI assistants in Yakusoku.
