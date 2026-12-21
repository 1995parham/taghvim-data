# Taghvim data

To change the data, see [CONTRIBUTING.md](CONTRIBUTING.md). Each change on `main` makes a new release of the extension automatically.

This repository contains the holidays and events, the Hijri corrections, and the daily photos for the Taghvim browser extension. Each build of the extension contains a copy of this repository, so the page shows it immediately and offline. After the page shows, it checks GitHub for changes (at most once in 10 minutes). When you push a change to the `main` branch, users see it on their next new tab after that check, or immediately when they click the ⟳ button.

## Event sets

The events are in two sets. Each set has its own folder with the same layout. The extension shows the events of both sets. When the two sets have an event with the same `id` on the same day (for example `christmas` and `new-year`), the extension shows it one time.

- `iran/`: the official holidays and occasions of Iran. A year file is for one Jalali year.
- `spain/`: the holidays of Spain, Catalonia, and the city of Barcelona, and other days that people in Barcelona know. A year file is for one Gregorian year.

## Files

| Path | Content |
| --- | --- |
| `iran/recurring.json` | Iranian events that occur on the same day each year, in the Jalali or the Gregorian calendar. |
| `iran/years/<jalali year>.json` | Iranian events for one Jalali year only. Put lunar (Hijri) holidays here, because their Jalali date changes each year. |
| `spain/recurring.json` | Spanish events that occur on the same Gregorian day each year. Put a holiday here only when it is a holiday in Barcelona every year. |
| `spain/years/<gregorian year>.json` | Spanish events for one Gregorian year only: the days that depend on Easter, the days that change each year, and the holidays that are not holidays in some years (for example, when they fall on a Sunday). |
| `backgrounds.json` | The list of daily background photos of the new tab page, with the location and the credit of each photo. |
| `backgrounds/` | The background photos: WebP, landscape, approximately 2560 px width and 400 KB. |
| `hijri.json` | Corrections for the Hijri (lunar) date. |
| `images/` | Images for the events of both sets. Square images of approximately 256×256 pixels are best. SVG, PNG, JPEG, and WebP are all good. |
| `schema.json`, `backgrounds.schema.json`, `hijri.schema.json` | JSON schemas. Editors such as VS Code use them to check the files. |

## Event format

```json
{
  "id": "yalda",
  "jalali": "09-30",
  "holiday": false,
  "title": { "fa": "شب یلدا", "en": "Yalda Night", "es": "Noche de Yalda" },
  "description": { "fa": "بلندترین شب سال.", "en": "The longest night of the year.", "es": "La noche más larga del año." },
  "image": "images/yalda.svg"
}
```

- `id`: a unique name with lowercase letters, digits, and hyphens.
- `jalali` or `gregorian`: use one of them. Use `MM-DD` in `recurring.json`. Use `YYYY-MM-DD` in a year file. In a year file of `iran/`, a `jalali` date must be in the year of the file. In a year file of `spain/`, a `gregorian` date must be in the year of the file.
- `holiday`: `true` makes the day red in the calendar. In `spain/`, use `true` only for a day that is a public holiday in Barcelona in that year.
- `title` and `description`: a string, or an object with `fa` (Persian), `en` (English), and `es` (Spanish). Write all three; the check warns when one is missing. Keep the description to one or two lines (a maximum of 160 characters).
- `image`: optional. A path in this repository (`images/x.png`). The extension does not load an image from another server, to keep its privacy policy.

## Add the lunar holidays of a year

The lunar holidays of a year are in the official calendar, which time.ir also shows. The dates of the calendar are a forecast: the moon-sighting committee (ستاد استهلال) announces the real first day of each Hijri month, and it can be one day later. When an announcement is different from the calendar, change the dates of that month in `iran/years/<year>.json` and the `start` of that month in `hijri.json`. In 1405, the announced months up to Rabi al-Thani 1448 were the same as the calendar; the months from Jumada al-Thani 1448 are still a forecast. The months of 1406 (Dhu al-Qa'dah 1448 to Shawwal 1449) come from the official calendar of 1406 and are also a forecast.

1. Get the official dates from the calendar of the University of Tehran Geophysics Institute (calendar.ut.ac.ir).
2. Create `iran/years/<year>.json` with `"year": <year>` and one event for each holiday.
3. Run `node scripts/validate.mjs`.
4. Push the change, or open a pull request. The `validate` GitHub Action runs the same check.

## Add the Spanish holidays of a year

In Barcelona, a year has 14 public holidays from three sources. Use the official sources:

- Spain: the resolution "fiestas laborales para el año <year>" of the Dirección General de Trabajo in the BOE (boe.es). It is published in October of the year before. Its annex also lists the holidays of Catalonia. The 2026 list is [BOE-A-2025-21667](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2025-21667) and the 2027 list is [BOE-A-2026-21254](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-21254).
- Catalonia: the order "calendari oficial de festes laborals a Catalunya per a l'any <year>" in the DOGC (dogc.gencat.cat). For 2027 it is Ordre EMT/52/2026.
- Barcelona: the two local holidays, usually Segona Pasqua (Whit Monday) and La Mercè (24 September). The city council publishes them; the [holiday calendar of the Ajuntament de Barcelona](https://ajuntament.barcelona.cat/calendarifestius/en) shows all 14 holidays of the year.

1. Create `spain/years/<year>.json` with `"year": <year>`.
2. Add the holidays that are not in `spain/recurring.json` with `"holiday": true`: Viernes Santo, Lunes de Pascua, Segunda Pascua, La Mercè, and the national holidays that change from year to year (15 August, 1 November, 6 December, 26 December). When one of them is not a holiday in that year (for example, it falls on a Sunday and Catalonia does not move it), add it with `"holiday": false`.
3. Add the other days of the year with `"holiday": false`: Dijous Gras, Martes de Carnaval, Domingo de Ramos, Domingo de Pascua, Día de la Madre (the first Sunday of May), and the change to summer time and to winter time (the last Sunday of March and of October). Copy the texts from the previous year.
4. Make sure that the holidays in `spain/recurring.json` are holidays in that year. If one is not, move it to the year files.
5. Run `node scripts/validate.mjs`.

## Daily backgrounds

The new tab page shows one photo from `backgrounds.json` each day. All users see the same photo on the same day. The photos in the build show immediately. The page downloads a photo that you add after the build, keeps it on the computer, and also downloads such photos for the next 3 days.

IMPORTANT: To change a photo or an event image, give the new file a new name. The extension uses the copy in its build for a known file name.

```json
{
  "id": "badalona-pont-del-petroli-sunset",
  "image": "backgrounds/badalona-pont-del-petroli-sunset.webp",
  "position": "center 40%",
  "place": { "fa": "پونت دل پترولی (اسکله نفت)", "en": "Pont del Petroli", "es": "Pont del Petroli" },
  "region": { "fa": "بادالونا، کاتالونیا، اسپانیا", "en": "Badalona, Catalonia, Spain", "es": "Badalona, Cataluña, España" },
  "description": {
    "fa": "غروب ساحل استاسیون بادالونا؛ اسکله‌ی قدیمی بارگیری نفت امروز گذرگاهی برای قدم زدن روی دریاست.",
    "en": "Sunset at Platja de l'Estació. The old oil-loading pier is now a walkway over the sea.",
    "es": "Atardecer en la playa de l'Estació. El antiguo muelle de carga de petróleo es hoy un paseo sobre el mar."
  },
  "credit": "Photo: Enric · CC BY-SA 4.0",
  "source": "https://commons.wikimedia.org/wiki/File:01_Platja_de_l%27Estaci%C3%B3_al_capvespre_(Badalona),_al_fons_el_pont_del_Petroli.jpg"
}
```

- `place` and `region`: the page writes them over the photo, in the bottom-right corner. Give `fa`, `en`, and `es`. For a place in Catalonia, write the Spanish text as a local writes it: keep the usual Catalan names, such as Platja, Passeig de Gràcia, or Sant.
- `description`: optional. One or two lines about the photo (a maximum of 160 characters). The page writes it under the location.
- `position`: the CSS `object-position` of the photo. Use it to keep the important part visible on wide screens, for example `center 40%`.
- `credit` and `source`: required. Most photos come from Wikimedia Commons. Their licenses (CC BY and CC BY-SA) require the name of the photographer and the license; for a CC0 photo, give the name anyway.

To add a photo, convert it to WebP with 2560 px width and approximately 400 KB, add an entry to `backgrounds.json`, and run `node scripts/validate.mjs`. With [cwebp](https://developers.google.com/speed/webp/docs/cwebp): `cwebp -size 400000 -pass 6 -m 6 -resize 2560 0 -metadata none in.jpg -o backgrounds/name.webp`. The `-metadata none` option removes the camera data (such as GPS) from the file.

## Hijri date

The extension calculates the Hijri date offline with the Umm al-Qura calendar. The official Iranian date uses moon sighting, so it can be one day different. Use `hijri.json` to correct it:

```json
{
  "adjust": 0,
  "months": [
    { "month": "1448-06", "start": "2026-11-11" },
    { "month": "1448-07", "start": "2026-12-10" }
  ]
}
```

- `months`: the official first day of each Hijri month, as a Gregorian date. Add each month in sequence when the official calendar announces it. A listed month applies to the 30 days from its start.
- `adjust`: the number of days to add to the Umm al-Qura date, for dates that no listed month covers. For example, `-1` makes the date one day earlier.

## Releases

Each push to `main` that passes the `validate` check makes a new release of the extension, with the code of the latest extension release and the new data. The release version adds a fourth number to the extension version, for example `1.4.0.12`.

- With the secret `TAGHVIM_RELEASE_TOKEN`, the release starts immediately. It is a fine-grained personal access token with "Contents: Read and write" on the extension repository.
- Without the secret, the extension repository finds the change at its daily check (03:17 UTC).
- For a fork, set the repository variable `EXTENSION_REPOSITORY` to `owner/repo` of the extension.
