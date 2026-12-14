# ប្រតិទិនខ្មែរ · Customizable Khmer Calendar

A Khmer lunar calendar you can make your own. Use it every day, then design a printable photo calendar for the year and download it as a PDF or as an editable file for Canva.

**Live site:** https://chhordalim14.github.io/khmer-calender-customize/

ប្រតិទិនខ្មែរដែលអាចកែប្រែបានតាមចិត្ត។ បង្ហាញថ្ងៃចន្ទគតិ (កើត/រោច) ខែចន្ទគតិ ឆ្នាំសត្វ ស័ក ព.ស. និងថ្ងៃបុណ្យជាតិ។ អាចបន្ថែមព្រឹត្តិការណ៍ ប្ដូរផ្ទៃខាងក្រោយ ពណ៌ និងពុម្ពអក្សរ ហើយរចនាប្រតិទិនរូបថតសម្រាប់បោះពុម្ព ឬនាំចេញទៅ Canva។

## Features

### Calendar (ប្រតិទិន)
- Every date shows its Khmer lunar day (e.g. ៥កើត, ១៤រោច). Sila days are marked with moon icons.
- Each month shows its lunar months, the Buddhist Era year (ព.ស.), the animal year and the ស័ក.
- Cambodian public holidays and Buddhist days, including the ones that follow the lunar calendar: Visak Bochea, Royal Plowing, Pchum Ben and the Water Festival.
- Your own events, with a time, colour, note and repeat (weekly, monthly, yearly, or **yearly on the same lunar date**).
- Khmer or Latin numerals, and the week can start on Sunday or Monday.

### Make it yours (ប្ដូររូបរាង)
- Background scenes (Angkor, lotus pond, night, rice fields, pastel), gradients, your own colours or your own photo. Each month can have its own background.
- Panel transparency, corner roundness, accent colour, light or dark panels, and 15 Khmer fonts.
- A clean pastel "cute" theme, plus **your own saved themes**.

### Print designer (រចនាសម្រាប់បោះពុម្ព)
- A 3:2 desk calendar: a cover, then a photo page and a calendar page for each month (25 pages).
- Add photos, then drag to position them and zoom.
- Tap any day to add a heart, circle, star or square, change its colour, or add a note that appears under the calendar.
- Add your own text, images and shapes to any page, with undo and redo.
- Design themes (colours, fonts, corner decorations), your own calendar-page background picture, and a transparent frame over the photo pages. You can save these as your own themes too.

### Export
- **PNG** of the current page, or a **PDF** of all pages (21 × 14 cm).
- **Editable PowerPoint (.pptx) for Canva:** upload it to Canva and it opens as one design. Every day number, lunar day, weekday and note is its own text box.
- **ZIP of layers for Canva:** full pages, transparent calendar-grid, title and notes PNGs, plus the Khmer text.

## How the lunar dates are calculated

The calendar uses the traditional Khmer *chhankitek* rules (aharkun, avoman, bodithey) to decide leap months (អធិកមាស) and leap days (អធិកវារៈ). The results were checked against official Cambodian holiday dates for 2022–2027. Public holiday dates can still change by government announcement, and Khmer New Year is shown as 14–16 April. Any holiday can be hidden in the settings.

## Where your data is saved

| Opened from | Your events, settings and designs |
|---|---|
| This GitHub Pages site | Saved only in this browser (local storage). Use **ចម្លងទិន្នន័យទាំងអស់** in settings to back up your data, and **នាំចូល** to restore it. |
| The claude.ai artifact version | Saved to your claude.ai account and synced across devices. Uploaded photos are stored with the artifact. |

Photos uploaded on GitHub Pages are made smaller so they fit in browser storage, which holds only a few photos. For a full photo calendar, use the claude.ai version, or export your work regularly.

## Running it locally

There's no build step and nothing to install: it's a single `index.html`. Open it in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Fonts come from Google Fonts. The PDF, ZIP and PowerPoint exports load jsPDF, JSZip and PptxGenJS from a CDN when you first use them, so exporting needs an internet connection.
