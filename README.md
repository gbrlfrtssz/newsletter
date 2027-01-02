# Harvest Newsletter

Version 1.6

Monthly team newsletter editor for Harvest Buffet, The Star Gold Coast.

It's a single page (`index.html`). Fill in the fields on the left and the A4 preview on the right updates as you type. **Export PDF** creates the whole newsletter, ready to print or share with the team.

## What's in it

- **Page 1:** the month, MVP of the month with quotes, Player in the Spotlight (photo, hobbies, dream job, more about), the Rising Star Award, a celebrations wall for birthdays and work anniversaries that resizes to fit everyone, and the Talking Point Bottle Competition chart.
- **Badge pages:** one page per person who got a badge (name, birthday, since, badges earned, latest badge, quote, given by, date).

- **Message tab:** writes the group chat message from what is in the newsletter. It is never added to the PDF.

- **QR CODE tab:** an A4 poster that sends people to your votes form, with its own PDF and JPG export. No code comes with this copy: paste the link of your form or attach the picture of its QR code.

## Quick tips

- **Months:** every month is its own edition. Change **Edition month** to start a new one clean, and use the buttons under it to open the last two. Older ones are in **All months**.
- **MVP votes:** save the link of your own votes form (no link comes with this copy). Open its results in Excel, copy the table with its titles and paste it under **Add the votes**. The January newsletter counts the December votes. Misspelt names are flagged for you to check, a tie asks you to choose, and up to 3 reasons fill in the quotes. The names of the people who voted are not kept.
- **Team tab (private, never in the PDF):** keep a list of the team as `NAME // DD/MM // MM/YYYY` (one per line, a 4th value is optional for badges so far). Typing a name on a badge fills in the birthday, start date and badge number. A red +1 shows on the Team tab until you choose **Save and export** when exporting the PDF. A button on Page 1 adds next month's birthdays and work anniversaries to the celebrations wall.
- **Badge titles:** pick from the dropdown (Takes good care, Creates fun, Leads with integrity, Lives our values, Builds memorable connections, Own it, Speak up, Takes action).
- **Chart:** copy the two columns (name and points) from Excel and paste them into the chart box.
- **Badges:** paste many people at once from Excel, in this column order: Name · Birthday (dd/mm) · Since · Badges earned · Badge title · Quote · Given by · Badge date (dd/mm/yyyy).
- **Dates:** written as `26/03` or `23/11/2026`, they turn into "26th of March" and "23rd of November 2026".
- **Online version (when it runs in Claude):** the fields wait until the latest version arrives. If this device has edits that never got online, it asks which version to keep.
- **Saving:** your work saves in the browser. Use **Backup .json** to keep a copy of every month and **Load backup** to bring it back. Photos are not in the backup.

## Run it

Open `index.html` in a browser, or turn on GitHub Pages for this repo. It needs internet the first time so it can load the fonts and the PDF tools.

This public copy has placeholder names only, and the Team list starts empty. Real team details, birthdays and photos are never stored in this repo. Anything you type stays in your own browser.
