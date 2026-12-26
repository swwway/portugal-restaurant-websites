# Restaurant and café websites in Portugal, December 2026

Totals from a check of all 2,006 different websites that OpenStreetMap lists for restaurants and cafés in Portugal, read on 25 and 26 December 2026 by [Aspthea](https://aspthea.com), a web design studio registered in Tallinn, Estonia. No restaurant is named: this repository holds totals only.

**Corrected on 26 December 2026.** The first version, published the day before, read three pages of each site at most, missed part of the text on them, and took the price lists of coffee sellers, room rates and dates for menus. It also counted phone numbers that were only in a link or belonged to someone else, and registered offices as addresses, and it did not see some of the links to menus. [What changed](#corrected-on-26-december-2026).

**The page with the findings and the method:** [English](https://aspthea.com/restaurant-websites-portugal) · [Português](https://aspthea.com/pt/restaurant-websites-portugal) · [Русский](https://aspthea.com/ru/restaurant-websites-portugal)

| What | Count | Share |
|---|---|---|
| Named restaurants and cafés in Portugal on OpenStreetMap | 30,981 |  |
| … of them with a web address | 2,998 | 9.7 % of places |
| Addresses left out: a social network, a listing, a booking or menu service, or not a web address | 700 |  |
| Different websites checked | 2,006 |  |
| Open as a site of their own | 1,380 | 68.8 % of websites checked |
| Do not open: an error, an empty page or no answer | 415 | 20.7 % of websites checked |
| … of them the domain itself no longer exists (NXDOMAIN) | 218 | 10.9 % of websites checked |
| Show only a stand-in page: coming soon, maintenance, hosting notice, domain for sale | 101 | 5.0 % of websites checked |
| Show someone else's page: a blog, another business, a casino | 81 | 4.0 % of websites checked |
| … of them a page for online casinos or betting | 41 | 2.0 % of websites checked |
| Did not let the script in, state unknown | 29 | 1.4 % of websites checked |
| Still the place's own site, with links or text about casinos on it (at least) | 13 | 0.9 % of websites that open |
| Phone in text | 1,203 | 87.2 % of websites that open |
| Address in text | 1,244 | 90.1 % of websites that open |
| Opening hours in text | 975 | 70.7 % of websites that open |
| Phone, address and opening hours, all three | 895 | 64.9 % of websites that open |
| Menu with prices in text | 383 | 27.8 % of websites that open |
| Menu, or part of it, only in a PDF | 336 | 24.3 % of websites that open |
| An English version | 767 | 55.6 % of websites that open |
| Livro de Reclamações on the home page | 689 | 49.9 % of websites that open |
| 200 characters of text or fewer before scripts run | 88 | 6.4 % of websites that open |
| Restaurant or café structured data | 324 | 23.5 % of websites that open |
| robots.txt closes the site to OAI-SearchBot (ChatGPT search) | 5 | 0.4 % of websites that open |
| robots.txt closes the site to GPTBot | 38 | 2.8 % of websites that open |
| Phone, address, hours and a menu with prices in text, and open to ChatGPT search | 282 | 14.1 % of websites checked |

The same table as data: [`figures.csv`](figures.csv).

**Em português:** verificámos os 2006 sites que o OpenStreetMap indicava para restaurantes e cafés em Portugal a 25 de dezembro de 2026, e lemo-los a 25 e 26 de dezembro. 415 não abrem, 41 abrem uma página de casinos ou apostas, e só 282 dão em texto o telefone, a morada, o horário e um menu com preços e estão abertos à pesquisa do ChatGPT. Os números e o método estão em [aspthea.com/pt/restaurant-websites-portugal](https://aspthea.com/pt/restaurant-websites-portugal).

## How it was counted

1. The list: every `amenity=restaurant` and `amenity=cafe` with a name in Portugal, from OpenStreetMap through Overpass, data as of 2026-12-25 20:57:21 UTC.
2. The addresses: the `website`, `contact:website` and `url` tags. Social networks, listings, booking and menu services were left out, and a website shared by several places, or answering at two addresses, was counted once.
3. The reading: the home page and the contact and menu pages it links to, as text, without running scripts. Where the phone, the address, the hours or the menu was missing there, we also read the pages the site links to, more than 50 of them on some sites, leaving out most news, event, gallery, room, job and legal pages. Most of the inner pages that turned the script away were read through a browser, also without running their scripts. The title of the browser tab is not text on the page. A phone number that is only in a link or in the code does not count, nor does the number or the address of someone else, such as an arbitration centre. An address is the place named so that it can be found: a postcode, or a street, a square, a beach or a shopping centre together with the town, also inside a sentence or in the name of the place itself. A town, alone or with half a postcode, is not an address, even where the site calls it one. The hours of an event, of a lunch menu or of a phone line are not opening hours.
4. Whose page it is: the phone, postcode or street on the map was looked for on the site itself, and the sites without a match were looked at one by one, watching for a namesake in another country. The site of the hotel, the chain or the university that a place belongs to counts as its own. A few addresses on the map lead to another restaurant or café in Portugal, most of them namesakes. They stay in the count: that is a restaurant's website too. Every address on the map that had opened was opened once more as it stands there, since some of them name an inner page or lead on to another site.
5. A menu "in text" has at least five prices of dishes or drinks on one page. Ready food to take away counts, packaged goods do not. Every menu counted was looked at, and so was the name of every PDF. A file on Google Drive, shown inside the page or opened by a script counts as a PDF. "Open to ChatGPT search" means that robots.txt lets OAI-SearchBot in, the home page carries no `noindex` tag and holds more than 200 characters of text before its scripts run. An English version is a page or a link of its own; `lang="en"` in the code alone does not count. A domain "no longer exists" when both Cloudflare's and Google's public DNS answer NXDOMAIN.

## What it does not show

- Volunteers fill in the map, so the true share of places with a website is probably higher than here.
- "Not found" does not mean "not there": a menu or opening hours in a picture, or drawn by a script, are not in these totals.
- The complaints book was looked for on the home page only. A site without it there does not necessarily break the law.
- Links about casinos were found by a search for words on the first three pages of each site, so the true number can be higher. Each of the 13 sites was then opened.
- It is one reading, on 25 and 26 December 2026.

Checked in both directions: a second, stricter set of rules went over every phone, address and opening time counted, and a third, wider one searched every page read of the sites counted without them, or without a menu. Wherever the rules disagreed, the page was looked at and the answer put right. On the sites counted without a menu, every page with five prices or more, three of them different, was looked at. Last came 200 random answers of "not found", 25 for each of four questions in each country, read by hand. Three were wrong: two phones and one set of opening hours, all on kinds of page the script had skipped. Those kinds of page were then read on every website with something missing: 345 more pages here, and 15 more answers found.

## Corrected on 26 December 2026

| What | 25 December | Now |
|---|---|---|
| Addresses left out: a social network, a listing, a booking or menu service, or not a web address | 673 | 700 |
| Different websites checked | 2,029 | 2,006 |
| Open as a site of their own | 1,411 | 1,380 |
| Show someone else's page: a blog, another business, a casino | 74 | 81 |
| Phone in text | 1,160 | 1,203 |
| Address in text | 1,154 | 1,244 |
| Opening hours in text | 851 | 975 |
| Phone, address and opening hours, all three | 740 | 895 |
| Menu with prices in text: 57 came off the list, 100 were added | 340 | 383 |
| Menu, or part of it, only in a PDF | 270 | 336 |
| Menu as a picture | 95 | withdrawn: about half of those we looked at were not menus |
| An English version | 787 | 767 |
| Livro de Reclamações on the home page | 695 | 689 |
| 200 characters of text or fewer before scripts run | 92 | 88 |
| robots.txt closes the site to GPTBot | 43 | 38 |
| Phone, address, hours and a menu with prices in text, and open to ChatGPT search | 211 | 282 |

## Licence

The totals: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "Aspthea" with a link to <https://aspthea.com/restaurant-websites-portugal>. The list of places comes from OpenStreetMap, © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL.
