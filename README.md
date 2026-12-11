# Christmas Countdown 2026 – Power BI

A Christmas tree drawn entirely with an SVG measure in DAX. One ornament lights up each day until Christmas, and the star turns gold on day 25.

![Screenshot](screenshot.png)

## Features
- **Real time mode:** uses today's date
- **Preview mode:** pick any day from 1 to 25 on the on-screen calendar
- Calendar is locked in Real time mode
- Card showing the days until Christmas
- Animated sparkles, twinkling fairy lights and a pulsing ring on today's ornament

## Files
- `Christmas Countdown 2026.pbix` – the Power BI report
- `Christmas Countdown DAX.txt` – every measure, readable as plain text

## How it works
The tree is one DAX measure (`Tree SVG`) that builds a picture as text. The measure's Data category is set to **Image URL**, so Power BI draws it as an image. Each ornament compares its day number to the active day and lights up if it has arrived.

## Dataset
https://github.com/datapopanalytics/WorkoutWednesdayPowerBI/blob/main/Christmas%20Countdown/Christmas%20Countdown%20Dataset.xlsx
