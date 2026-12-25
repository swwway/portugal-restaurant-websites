# Restaurant and café websites in Portugal, December 2026

Totals from a check of all 2,029 different websites that OpenStreetMap lists for restaurants and cafés in Portugal, read on 25 December 2026 by [Aspthea](https://aspthea.com), a web design studio registered in Tallinn, Estonia. No restaurant is named: this repository holds totals only.

**The page with the findings and the method:** [English](https://aspthea.com/restaurant-websites-portugal) · [Português](https://aspthea.com/pt/restaurant-websites-portugal) · [Русский](https://aspthea.com/ru/restaurant-websites-portugal)

| What | Count | Share |
|---|---|---|
| Named restaurants and cafés in Portugal on OpenStreetMap | 30,981 |  |
| … of them with a web address | 2,998 | 9.7 % of places |
| Addresses left out: a social network, a listing, or not a web address | 673 |  |
| Different websites checked | 2,029 |  |
| Open as a site of their own | 1,411 | 69.5 % of websites checked |
| Do not open: an error, an empty page or no answer | 415 | 20.5 % of websites checked |
| … of them the domain itself no longer exists (NXDOMAIN) | 218 | 10.7 % of websites checked |
| Show only a stand-in page: coming soon, maintenance, hosting notice, domain for sale | 100 | 4.9 % of websites checked |
| Show a page that has nothing to do with the restaurant or café | 74 | 3.6 % of websites checked |
| … of them a page for online casinos or betting | 40 | 2.0 % of websites checked |
| Did not let the script in, state unknown | 29 | 1.4 % of websites checked |
| Still the place's own site, with links or text about casinos on it (at least) | 13 | 0.9 % of websites that open |
| Phone in text | 1,160 | 82.2 % of websites that open |
| Address in text | 1,154 | 81.8 % of websites that open |
| Opening hours in text | 851 | 60.3 % of websites that open |
| Phone, address and opening hours, all three | 740 | 52.4 % of websites that open |
| Menu with prices in text | 340 | 24.1 % of websites that open |
| Menu in a PDF | 270 | 19.1 % of websites that open |
| Menu as a picture | 95 | 6.7 % of websites that open |
| An English version | 787 | 55.8 % of websites that open |
| Livro de Reclamações on the home page | 695 | 49.3 % of websites that open |
| 200 characters of text or fewer before scripts run | 92 | 6.5 % of websites that open |
| Restaurant or café structured data | 330 | 23.4 % of websites that open |
| robots.txt closes the site to OAI-SearchBot (ChatGPT search) | 6 | 0.4 % of websites that open |
| robots.txt closes the site to GPTBot | 43 | 3.0 % of websites that open |
| Phone, address, hours and a menu with prices in text, and open to ChatGPT search | 211 | 10.4 % of websites checked |

The same table as data: [`figures.csv`](figures.csv).

**Em português:** verificámos os 2029 sites que o OpenStreetMap indica para restaurantes e cafés em Portugal, a 25 de dezembro de 2026. 415 não abrem, 40 abrem uma página de casinos ou apostas, e só 211 dão em texto o telefone, a morada, o horário e um menu com preços e estão abertos à pesquisa do ChatGPT. Os números e o método estão em [aspthea.com/pt/restaurant-websites-portugal](https://aspthea.com/pt/restaurant-websites-portugal).

## How it was counted

1. The list: every `amenity=restaurant` and `amenity=cafe` with a name in Portugal, from OpenStreetMap through Overpass, data as of 2026-12-25 20:57:21 UTC.
2. The addresses: the `website`, `contact:website` and `url` tags. Social networks, listings and booking services were left out, and a website shared by several places, or answering at two addresses, was counted once.
3. The reading: the home page and the contact and menu pages it links to, as text, without running scripts.
4. Whose page it is: the phone, postcode or street on the map was looked for on the site itself, and the sites without a match were looked at by eye.
5. A menu "in text" has at least five prices. An English version is a page or a link of its own, `lang="en"` in the code alone does not count. A domain "no longer exists" when both Cloudflare's and Google's public DNS answer NXDOMAIN.

## What it does not show

- Volunteers fill in the map, so the true share of places with a website is probably higher than here.
- Up to three pages of each site were read. "Not found" does not mean "not there".
- The complaints book was looked for on the home page only. A site without it there does not necessarily break the law.
- Links about casinos were found by a search for words, and each of the 13 sites was then opened, so the true number can be higher.
- It is one reading on one day.

In random samples checked against the pages, opening hours were really there on 58 of 60 sites where the script counted them, and it had missed them on no more than two of 40 sites where it counted none.

## Licence

The totals: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "Aspthea" with a link to <https://aspthea.com/restaurant-websites-portugal>. The list of places comes from OpenStreetMap, © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL.
