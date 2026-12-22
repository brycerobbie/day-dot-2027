# Day Dot 2027

**A numerical journal for 2027. One coloured dot for every hour of your year.**

### [Open Day Dot →](https://brycerobbie.github.io/day-dot-2027/)

![Day Dot 2027, showing a sample week as rows of coloured dots](docs/cover.jpg)

Tap a category, and the hour is logged. Do that through the year and you can see where all 8,760 hours went: how much you slept and worked, and how much of the time was your own.

It's one HTML file, with no account, no install and no tracking. Fork it and make it yours.

## See it work

<table>
  <tr>
    <th>Log a day</th>
    <th>Look back at the week, month or year</th>
  </tr>
  <tr>
    <td valign="top"><img src="docs/log-a-day.gif" width="360" alt="Animation: tapping category buttons fills the 24 hours of a day, one dot per tap"></td>
    <td valign="top"><img src="docs/week-month-year.gif" width="360" alt="Animation: switching the summary between week, month and the whole of 2027"></td>
  </tr>
</table>

All the hours in these pictures are made up.

## What you can use it for

- **See where your time goes.** Compare what you think you do with what you log.
- **Check your own time.** The big number counts everything except sleep and work.
- **Notice what changed.** A full week or month is compared with your usual, once there are four full weeks before it.
- **Watch your sleep.** See your average night, and your earliest and latest bedtimes and wake times.
- **Keep a simple record of the year.** There are no goals, streaks or scores.

## Examples

| A week, hour by hour | A month at a glance |
|---|---|
| ![A week shown as seven rows of 24 dots](docs/week.jpg) | ![A month shown as one row of dots per day](docs/month.jpg) |
| **The whole year** | **The same week as a pie, in dark mode** |
| ![All twelve months of 2027 as small dot grids](docs/year.jpg) | ![A donut chart of personal time by category](docs/pie.jpg) |

## Start using it

Pick one:

1. **Right now.** Open the [live page](https://brycerobbie.github.io/day-dot-2027/) on your phone or computer. You get your own blank tracker.
2. **On your computer.** Download [`index.html`](index.html) and open it in a browser.
3. **On your own web address.** Fork this repo, open **Settings → Pages**, choose **Deploy from a branch**, then pick `main` and save. GitHub gives you a link that works on your phone too.
4. **In Claude.** Open the [Day Dot template](https://claude.ai/artifact/Rp54ahe6WwUJuCm15C2abw) and make your own copy.

Then tap a category for each hour. To fix one, tap its dot and choose again. You can fill in any day of 2027, including days ahead.

## Where your hours are kept

**In a browser, your entries are stored on your own device, and nowhere else. They aren't encrypted, and neither are backup files.** Anyone who can use your browser, or open a backup, can read them.

| How you use it | Where the hours are saved |
|---|---|
| The live page, your own web address or a downloaded file | In that browser, on that device |
| Your own copy in Claude | In that copy's private storage |

- In a browser, your hours are never sent anywhere. The page's security policy blocks its own network requests.
- Hosting the page publicly shares the empty tracker, not your hours.
- Every tap saves straight away. Come back to the same page in the same browser and your hours are there.
- Hours don't sync between browsers or devices by themselves. Use a backup file to move them.
- Clearing your browser's site data deletes them. Some browsers also clear data for sites you haven't opened in a while, so save a backup now and then.

### Back up or move your hours

These buttons are at the bottom of the page when you use it in a browser.

1. Choose **Save a backup**. You get one small file with all your hours. On a phone, you can save it to your files or send it to another device.
2. On the other device, open Day Dot and choose **Load a backup**.

Loading adds the backup's hours to what's already there. If an hour is different in each place, Day Dot asks which to keep. **Undo** takes the whole load back until you close or reload the page.

The file isn't encrypted, so keep it somewhere private. If you fork this repo, don't add your backup to it. Files with the original backup name are ignored by Git, but uploading one through the GitHub website skips that check.

## Make it yours

Everything is in `index.html`. Search for these lines:

| To change | Search for |
|---|---|
| Short category names, on the buttons | `const cat=` |
| Full category names | `const names=` |
| Colours, light set then dark set | `const palettes=` |
| Icons | `const icons=` |
| Which categories count as your own time | `const own=` (change `isOwn` beside it too) |

Keep 12 categories, in the same order in every list. Saved hours refer to a category by its position, so changing the order changes what past hours mean.

A few parts expect certain positions: the first is Sleep, the second is Work and the seventh is Relax. Leave those three where they are.

You can also ask Claude to do it. Give it `index.html` and try:

> Change the Party category to Study, with a book icon and a dark green colour. Keep the category order and the saved data format the same.

The dates are set for 2027. Moving to 2028 takes more than changing the number, because it's a leap year.

## How it was made

Day Dot started as a spreadsheet for tracking every hour. I described what I wanted to [Claude](https://claude.ai), and we built it from there: the layout, the liquid glass look, the charts and the tests. It began as a Claude artifact, and this repo is the version anyone can fork.

Take it as a starting point. Change the categories, change the look, or use the idea to build something else.

## Licence

[MIT](LICENSE). Use it, change it and share it, and keep the licence notice.

Made by Bryce Robbie, [@bryrobbie](https://www.instagram.com/bryrobbie/).
