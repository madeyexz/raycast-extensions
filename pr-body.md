## Description

This update cleans up city search in Query World Time and replaces the white clock card in the List detail.

**Search**
- Search results no longer repeat a city's timezone in an "Other" section. For example, `taipei` showed Taipei under Cities and `Asia/Taipei` under Other. Raw IANA timezones, such as `UTC` or `Europe/Rome`, now show in a "Timezones" section only when no city matches.
- The top match stays selected while you type. Before, Raycast's built-in filter showed `Asia/Taipei` first, and the Cities section appeared a moment later and moved the selection. The extension now does the search itself (`filtering={false}`), so all sections update in the same render.
- Cities show their country instead of their region: "Milan  Italy", not "Milan  Lombardia". The detail panel still shows the full "Milan, Lombardia, Italy".
- Starred timezones are still listed first and match by alias or timezone name.

**List detail clock**
- The white card is replaced by a large time, a 24-hour bar labeled 0 to 24 that marks daylight (6 to 18) and the current hour, and a line with the date and the time difference from your computer, such as "Tomorrow, Mon, Dec 21 · 13h ahead".
- The time and date line are black SVG text tinted with `raycast-tint-color=raycast-primary-text` / `raycast-secondary-text`, so they follow light and dark mode, also when the theme changes while the command is open. The images are data URIs; the extension writes no files.
- The "Show Clock" preference still hides it.

## Screencast

Demo video: [world-clock-search-demo-v2.mp4](https://github.com/madeyexz/raycast-extensions/blob/world-clock-search-cleanup-media/world-clock-search-demo-v2.mp4?raw=true)

| Search `taipei` | Search `milan` | Search `utc` (no city matches) |
| --- | --- | --- |
| ![taipei](https://github.com/madeyexz/raycast-extensions/blob/world-clock-search-cleanup-media/search-taipei.png?raw=true) | ![milan](https://github.com/madeyexz/raycast-extensions/blob/world-clock-search-cleanup-media/search-milan.png?raw=true) | ![utc](https://github.com/madeyexz/raycast-extensions/blob/world-clock-search-cleanup-media/search-utc.png?raw=true) |

| Light | Dark |
| --- | --- |
| ![Taipei light](https://github.com/madeyexz/raycast-extensions/blob/world-clock-search-cleanup-media/taipei-light.png?raw=true) | ![Taipei dark](https://github.com/madeyexz/raycast-extensions/blob/world-clock-search-cleanup-media/taipei-dark.png?raw=true) |
| ![Auckland light](https://github.com/madeyexz/raycast-extensions/blob/world-clock-search-cleanup-media/auckland-light.png?raw=true) | ![Auckland dark](https://github.com/madeyexz/raycast-extensions/blob/world-clock-search-cleanup-media/auckland-dark.png?raw=true) |

## Checklist

- [x] I read the [extension guidelines](https://developers.raycast.com/basics/prepare-an-extension-for-store)
- [x] I read the [documentation about publishing](https://developers.raycast.com/basics/publish-an-extension)
- [x] I ran `npm run build` and [tested this distribution build in Raycast](https://developers.raycast.com/basics/prepare-an-extension-for-store#metadata-and-configuration)
- [x] I checked that files in the `assets` folder are used by the extension itself
- [x] I checked that assets used in the `README` are located outside the metadata folder if they were not generated with our [metadata tool](https://developers.raycast.com/basics/prepare-an-extension-for-store#how-to-use-it)
