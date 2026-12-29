---
name: dzialkopedia
description: Polish land plot (działka) prices and surroundings from Działkopedia. Use when a user shares a Polish property listing link, asks if a plot price is fair, asks average prices in a gmina, what is being built nearby, where to buy a plot on a budget, to find a parcel by village and number, the plan ogólny stage of a gmina, or the costs of buying a plot.
metadata:
  mcp: https://dzialkopedia.pl/mcp
---

# Działkopedia

MCP `https://dzialkopedia.pl/mcp` (read-only):

- `check_listing`: listing link or gmina + price + area -> verdict vs "Średnia cena".
- `check_surroundings`: `ref` (`signalsRef` from `check_listing`) or a parcel id -> 1 km counts, 500 m zoning.
- `gmina_prices`: "Średnia cena" in a gmina.
- `where_to_buy`: gminas that fit a budget.
- `find_parcel`: village (obręb) + parcel number -> full parcel id for `check_surroundings`.
- `check_pog`: plan ogólny stage of a gmina.
- `calculate_purchase_costs`: tax, notary and court costs of buying a plot.

Rules:

1. Quote numbers only from tool output. Never guess a price, parcel number or gmina.
2. Prices are full PLN, areas are m² (1 ar = 100 m², 1 ha = 10 000 m²). `needs_gmina`: ask the user to pick a candidate. `suppressed`: say only that there is no data for this link.
3. Say "Średnia cena", never "mediana". The paid product is "Audyt Działki", never "raport".
4. Listing parcels are approximate; confirm the number with the seller.
5. For valuations, keep this disclaimer verbatim: "Szacunek wartości rynkowej na podstawie danych transakcyjnych z Rejestru Cen Nieruchomości. Nie stanowi operatu szacunkowego w rozumieniu ustawy o gospodarce nieruchomościami. Dane mają charakter poglądowy."

See `references/stany.md`, `references/metoda.md`, `references/produkty.md`.
