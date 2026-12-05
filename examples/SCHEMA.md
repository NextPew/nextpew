# Public parish data shape

NextPew does not publish a standalone `parishes.json` file. Each page on [nextpew.com](https://nextpew.com) embeds a compact JSON payload in a `<script id="hh-data" type="application/json">` tag. The sample in `parish.sample.json` is that payload for one church, [St. Michael the Archangel in Muskegon](https://nextpew.com/michigan/west-michigan/parish/st-michael-the-archangel-muskegon/), captured on 5 December 2026, plus the source lines printed on that page.

Region-level indexes of towns and ZIP codes appear in the same payload on region pages. They are omitted from the sample because they are not part of a single parish record. A contact address that appears on live pages is also omitted from this showcase.

Times in the payload are minutes from local midnight (for example, `540` is 9:00 AM, `1080` is 6:00 PM). The region’s timezone is `America/Detroit` (Eastern). Day-of-week values use `0` for Sunday through `6` for Saturday.

## Page wrapper

| Field | Meaning |
| --- | --- |
| `tz` | IANA timezone, e.g. `America/Detroit` |
| `tzl` | Short timezone label, e.g. `ET` |
| `tzn` | Timezone name, e.g. `Eastern` |
| `rn` | Region name, e.g. `West Michigan` |
| `base` | URL path for the region, e.g. `/michigan/west-michigan` |
| `sn` | Site name, `NextPew` |
| `parishes` | Array of parish records. On a parish page this has one entry. On the region page it has every church in the region. |
| `events` | Array of schedule rows (Mass, confession, adoration) for the parishes in this payload |
| `holydays` | Upcoming holy days and similar dates, with any times already posted |

## Parish record

| Field | Meaning |
| --- | --- |
| `n` | Church name |
| `s` | URL slug |
| `c` | City or place name shown on the listing |
| `a` | Shorter area name (often the municipality) |
| `co` | County |
| `ad` | Street address, city, state, and ZIP |
| `u` | Path to the NextPew parish page |
| `w` | A `0` or `1` flag included on every parish in the public payload. The payload itself does not label this field. |
| `sd` | Source date (`YYYY-MM-DD`), the date of the bulletin or page the times were last taken from |
| `ph` | Phone number as a `tel:` URL |
| `lat`, `lon` | Coordinates |
| `gp` | `1` when the map pin is the church’s location; `0` when the pin is approximate (the site labels this “town center” / “approx.”) |

Parish websites, bulletin links, and the “How we checked” note are printed on the HTML page. They are not fields in this payload. The sample file copies those into `sourcesFromPage`.

## Event (schedule row)

| Field | Meaning |
| --- | --- |
| `p` | Index of the parish in the `parishes` array (`0` on a single-parish page) |
| `k` | Kind: `mass`, `confession`, or `adoration` |
| `d` | Day of week, `0` = Sunday … `6` = Saturday |
| `s` | Start time, minutes from midnight |
| `e` | End time, minutes from midnight, or `null` when only a start is listed |
| `n` | Note shown with the time (language, chapel name, “this week only”, and so on). May be an empty string. |

Other keys appear only when they apply:

| Field | Meaning |
| --- | --- |
| `l` | Language code for a Mass, e.g. `en`, `es`, `la` |
| `mt` | Mass type: `sunday`, `weekday`, `vigil`, or `holyday` |
| `v` | `1` when the Mass is a Saturday (or other) vigil |
| `dt` | A specific calendar date (`YYYY-MM-DD`) for a one-time time, such as a holy day |
| `hd` | Holy-day name, when this row is for a holy day |
| `ex` | `1` when the time is for this week only, as printed in a bulletin |
| `first` | `1` when the time is only on the first such weekday of the month |
| `sn` | Seasonal range, e.g. `{ "from": "easter", "to": "last-sun-oct" }` |
| `cancelled` | Dates (`YYYY-MM-DD`) when this standing time is cancelled |
| `cf` | “Needs check” / not-confirmed notes: objects with `date` and `text`. The `text` quotes or describes what the source does and does not say. |
| `derived` | `1` when the time is marked as derived from a standing rule (for example, “30 min before Mass”) rather than a clock time printed for that service |

## Holy day entry

| Field | Meaning |
| --- | --- |
| `date` | Calendar date (`YYYY-MM-DD`) |
| `name` | Name of the day |
| `ob` | `true` when it is a holy day of obligation |
| `note` | Short explanation (obligation, transferred feast, times not yet posted, and so on) |
| `status` | e.g. `pending`, `listed`, `sunday` (the regular Sunday Masses fulfill it) |
| `n` | Count of parishes in the region that already have a time posted for this date |
| `t` | Array of times already posted, using the same event fields (`p`, `k`, `s`, and so on) |

## Source quotes

Source quotes are not a field on the parish record itself. They appear:

- in the parish page footer, under **Sources** and **How we checked**
- sometimes in an event’s `cf` text, when a time is marked Needs check

The sample file repeats the footer lines for St. Michael the Archangel, including the quoted chapel hours: “Open 6:00 a.m. to 6:00 p.m. every day.”
