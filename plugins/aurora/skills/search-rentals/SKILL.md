---
name: search-rentals
description: Searches live rental listings (apartments, houses and rooms for rent) in Chicago, Philadelphia, New York City and San Francisco with Aurora's rentals index. Applies to requests such as “find a 2 bedroom near Dolores Park under $4,000 that allows dogs” or “studios in Williamsburg with a gym”.
---

# Rental search

## When to use it

Use `aurora_search_rentals` when the user looks for a home to rent in Chicago, Philadelphia, New York City or San Francisco. It is read-only: it places no calls, needs no name or phone number, and is safe to run without asking. For another city, say that Aurora's rentals index covers these four cities only.

## Ask in the renter's words

Pass the request as `query` in the user's own words, with every detail they gave: city or neighborhood, a place to be near, budget, bedrooms, bathrooms, room or whole home, move-in date, and any wish (“I have a dog”, “somewhere bright”, “no carpet”). Do not split it into fields or drop details: Aurora reads the text itself. If the city is missing and the place does not imply it, ask which city.

Every part of the query is a filter:

- A home that states a value outside a filter is left out. A home that does not state it stays, marked `unknown` for that filter.
- Aurora checks each wish on the best-matching homes from the listing text and photos, removes the homes that fail one, and ranks the rest by the number of wishes confirmed.

## Present the results

Show a numbered list. For each home give the monthly rent (or “price on request”), beds and baths, the address or title, the source, and the listing `url` so the user can open it. Under each home, list its wishes:

- `yes` with its `evidence`: say whether the listing text states it or the photos show it.
- `unknown`: the listing does not say; suggest that the user asks the landlord.

Mark a home whose `status` is `unconfirmed`: Aurora could not confirm it recently, and it may still be listed. Suggest opening the listing to check.

Report `understood` when it differs from what the user meant, and any `ignored` wishes. `candidates` counts the homes that pass the filters before the wishes are checked; do not present it as the number of matches.

## Refine and continue

For “show more”, call `aurora_search_rentals` again with only `cursor` set to the last `next_cursor`. For a changed request (“under $3,500 instead”), run a new search with the full updated query and no cursor.

The results hold no landlord phone numbers or emails. To contact a landlord, the user opens the listing. Do not use `aurora_create_request` to call about a listing unless the user asks for a call and gives the number to call.
