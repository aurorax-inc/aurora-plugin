---
name: manage-requests
description: Handles requests to find establishments, shortlist local services using available host search, call people or organizations on the user’s behalf, and retrieve earlier call results. Applies to everyday requests such as finding a community center, coordinating a pickup, checking progress, or comparing quotes.
---

# Concierge calls and search

## Choose the search workflow

For homes to rent in Chicago, Philadelphia, New York City or San Francisco, follow the [rental search skill](../search-rentals/SKILL.md): `aurora_search_rentals` searches Aurora's own listings index and places no calls.

For “which places from yesterday’s calls had Saturday openings?”, locate the earlier request and read its results. For a named establishment, phone number, or address, use the results search below. For a comparison by availability or price, inspect the request snapshot and compare the reported answers. Both are read-only lookups.

For “find clinics near me,” ask for the search area if it is unknown. Use the host’s available read-only web or places search. Show a numbered shortlist with names, addresses, sources, and requested details where available. Label published hours or prices as such. Finish after presenting the list so the user can refine it, choose a contact, or stop. A shortlist requires no callback number.

If the host has no search tool, explain that fresh listings are unavailable in this session. Never use `aurora_create_request` as a fallback for a lookup: its discovery mode can place calls. Selecting “the second one” identifies a place; “call the second one” authorizes outreach. Resolve that selection against the displayed list and use only the selected target with discovery disabled.

## Call people or establishments

Use `aurora_create_request` when the user asks you to make a call on their behalf, even without naming a tool or service. Carry forward the user’s objective and limits. A request to check availability authorizes an inquiry. Book or reschedule only when the user asks for that action. Use the end user's real full name and E.164 callback number. Ask for missing required details.

- For “call my neighbor about the pickup,” use the supplied name and phone number with `is_business: false` and disable discovery. Ask for missing contact details.
- For “call only these two clinics,” supply the specified targets and set `auto_discover_relevant_businesses` to false.
- For “find and call community centers near my office about wheelchair access,” the user has authorized calls. Use the office location if known or ask for it, then enable discovery within the requested area.

Keep the returned request ID. If submission times out, look up the user's existing requests before retrying. If the outcome is still uncertain, tell the user and stop to avoid duplicate calls.

## Resume a request

Use `aurora_get_request` for a known ID. Otherwise, look up requests with `aurora_list_user_requests` using the end user's E.164 number. If multiple requests fit, ask which one they mean before changing anything.

Follow the next action returned by Aurora and the tools available in the current host. For a pending form, collect the user's answers and resume the same request. For active calls, use the advertised wait mechanism when the user wants an update. For calls scheduled later, report the scheduled time and request ID.

## Handle cancellations

For “stop calling clinics,” use `aurora_cancel_request` on the identified active request and report the returned status. Any confirmed appointment or order remains in place.

For “cancel my appointment,” identify the booking. If contacting the business is necessary, ask whether Aurora should call unless the user already authorized that call. Use a targeted outreach request for that business and report the booking as cancelled only when the business confirms. For “cancel it,” ask whether the user means the outreach or the booking when both are plausible.

## Report results

For a search within an existing request, use `aurora_search_results_for_request` with its ID and a business name, phone number, or address. Return matching results even when the user has not asked for a transcript.

Answer the user's original question using the latest request snapshot. Distinguish confirmed outcomes from unanswered or scheduled calls. For “what did the second clinic say?”, identify the matching business and call with `aurora_search_results_for_request` before retrieving its transcript. Generate a recording link only when requested.
