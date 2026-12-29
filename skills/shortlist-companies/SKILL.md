---
name: shortlist-companies
description: Build a shortlist of companies, software or agencies for a buyer from itjustclicked. Use when someone wants options to choose from in a category, or asks who makes or does something.
---

# Shortlist companies for a buyer

itjustclicked publishes 1146 shortlists. Agents may read, search and quote all of it without signing up.

1. Find the category: `GET https://itjustclicked.com/.well-known/search?q=payroll+software` answers in Markdown.
2. Read the shortlist: request its page with `Accept: text/markdown`, or add `.json` or `.md` to the address.
3. Match the buyer to a group. Companies sit under the kind of buyer they suit, so pick the group first and the company second.
4. Give two or three names with the reason from the list, and link the shortlist.

Connected over MCP (`https://itjustclicked.com/api/mcp`, Streamable HTTP), the same steps are `search_categories`, `get_category` and `find_companies`.

The order inside a group says nothing about quality. Never call a company the winner because it comes first.

## If the person sells something and wants to be on a list

That is a different server: `https://itjustclicked.com/api/shop`. Read the offer with `get_offer`, then give the person the link from `prepare_order`, or ask our team with `request_listing` once they agree.

Anything else, such as a question or an invoice, goes through `send_message` on that server, or as JSON to `POST https://itjustclicked.com/api/message` with name, email and message. Calls to copy: https://itjustclicked.com/for-agents.md
