## Description

Query World Time was slow because it asked [TimeAPI](https://www.timeapi.io) for every selection. Selecting a timezone such as `Europe/Rome` took several seconds, and TimeAPI often returned HTTP 502, so no time showed and the Star action did not appear. This update computes all times on the computer and makes city search cover real cities.

**Local time, no network**

- The timezone list comes from `Intl.supportedValuesOf("timeZone")`, and times come from `Intl.DateTimeFormat`. Query World Time and the menu bar make no network requests now. Query IP Time still uses TimeAPI and ip-api, because it needs them.
- Every timezone row shows its current time, not only the selected row. Selecting a row shows its details at once.
- The List detail panel shows the same digital clock card as the starred Grid cards (light by day, dark at night) instead of the hour-hand icon.
- Starring a timezone no longer calls TimeAPI, so it cannot fail.
- `Intl` still returns some old CLDR names, such as `Asia/Calcutta` and `Europe/Kiev`. A small map shows the current IANA names (`Asia/Kolkata`, `Europe/Kyiv`) that TimeAPI used, and `UTC` stays in the list.
- I removed the TimeAPI calls, constants, and types that only these features used.

**Starred timezones follow daylight saving time**

- Starred timezones used to save a fixed `utc_offset` and compute their time from it, so the time was 1 hour wrong after a daylight saving change. They now compute the time and offset from the saved IANA name each time they load.
- Saved data from older versions keeps working, with no migration. Every name TimeAPI returned is accepted by `Intl`. I tested this in Raycast: I starred a timezone with the current store version, then opened it with this version.

**Search any city**

- Typing a city shows a **Cities** section with each matching city, its state or country, and its current time, for example `Portland` (Oregon), `Portland` (Maine), and `Portland` (Victoria). Larger cities come first.
- The data is the MIT [city-timezones](https://github.com/kevinroberts/city-timezones) package (7,300 cities). It replaces the hand-written table of 40 timezones. Names match without accents (`zurich`), and a few common names from the old table still work (`NYC`, `Bangalore`, `Saigon`, `Silicon Valley`).
- Starring a city saves its timezone with the city name as its alias.
- The dataset adds about 1 MB to the Query World Time bundle (320 KB to 1.3 MB). The menu bar command does not load it (36 KB, the same as before). Some small towns, such as Cupertino and Palo Alto, are not in the dataset.

## Screencast

Before: `Europe/Rome` 4 seconds after selection, with TimeAPI returning 502. No time and no Star action:

![Before: Europe/Rome without a time](https://github.com/madeyexz/raycast-extensions/blob/world-clock-local-time-screenshots/base-rome-4.png?raw=true)

After: the same search shows the city and the timezone at once:

![After: rome](https://github.com/madeyexz/raycast-extensions/blob/world-clock-local-time-screenshots/city-rome.png?raw=true)

City search for `San Francisco` and `Portland`:

![San Francisco](https://github.com/madeyexz/raycast-extensions/blob/world-clock-local-time-screenshots/city-sf.png?raw=true)

![Portland](https://github.com/madeyexz/raycast-extensions/blob/world-clock-local-time-screenshots/city-portland.png?raw=true)

A city that was not in the old table (`Hsinchu`):

![Hsinchu](https://github.com/madeyexz/raycast-extensions/blob/world-clock-local-time-screenshots/city-Hsinchu.png?raw=true)

Grid layout with digital and analog clock cards, and a city search (`Tokyo`):

![Grid with digital cards](https://github.com/madeyexz/raycast-extensions/blob/world-clock-local-time-screenshots/grid-digital.png?raw=true)

![Grid with analog cards](https://github.com/madeyexz/raycast-extensions/blob/world-clock-local-time-screenshots/grid-analog.png?raw=true)

![Grid city search](https://github.com/madeyexz/raycast-extensions/blob/world-clock-local-time-screenshots/grid-city.png?raw=true)

Menu bar, with a starred city and its offset from the IANA name:

![Menu bar](https://github.com/madeyexz/raycast-extensions/blob/world-clock-local-time-screenshots/menubar.png?raw=true)

@koinzhang, please tell me if you want any of these changed or left out.

## Checklist

- [x] I read the [extension guidelines](https://developers.raycast.com/basics/prepare-an-extension-for-store)
- [x] I read the [documentation about publishing](https://developers.raycast.com/basics/publish-an-extension)
- [x] I ran `npm run build` and [tested this distribution build in Raycast](https://developers.raycast.com/basics/prepare-an-extension-for-store#metadata-and-configuration)
- [x] I checked that files in the `assets` folder are used by the extension itself
- [x] I checked that assets used in the `README` are located outside the metadata folder if they were not generated with our [metadata tool](https://developers.raycast.com/basics/prepare-an-extension-for-store#how-to-use-it)
