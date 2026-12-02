# Random-Group-Generator

A simple web page that splits a list of names into random groups. Upload an Excel or CSV file, choose a group size or a number of groups, and get shuffled groups on screen and as a downloadable Excel file.

Everything runs in your browser. Your file is never uploaded anywhere.

## How to use it

1. Open the page: https://github.com/zq5li/Random-Group-Generator
2. Download the template (**Download the Excel template** link on the page, or `template.xlsx` in this repo).
3. Fill in one person per row: First Name in column A, Last Name in column B. Delete the grey example row.
4. Save the file, then choose it on the page (or drag it in).
5. Pick **People per group** or **Number of groups**, enter a number, and click **Make groups**.
6. Click **Shuffle again** for a new random result, or **Download Excel** to save the groups as `groups.xlsx`.

## Your file

- Accepted formats: `.xlsx`, `.xls`, `.csv`. Only the first sheet is read.
- If the headers are `First Name` and `Last Name`, the page combines them automatically. Otherwise, choose the column that holds the names.
- Extra columns (such as Email or Team) are allowed and are carried into the downloaded results.
- If your file has no header row, untick **First row is a header**.

## How groups are sized

Groups are as even as possible, so sizes never differ by more than 1.

- 11 people in groups of 2 gives four groups of 2 and one group of 3.
- 14 people in groups of 5 gives groups of 5, 5 and 4.

## Downloaded Excel file

- **Groups** sheet: every person with their group, plus all original columns.
- **Side by side** sheet: one column per group, easy to print or share.

## Files in this repo

| File | Purpose |
|---|---|
| `index.html` | The whole app (page, styles and code in one file) |
| `template.xlsx` | Starter spreadsheet with First Name and Last Name columns |
| `README.md` | This file |

## Publishing it yourself (GitHub Pages)

1. Put `index.html` and `template.xlsx` in the top level of your repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your `main` branch and the `/ (root)` folder, then save.
4. After a minute or two, the page is live at the link shown on that settings page.

## Notes

- The page loads the [SheetJS](https://sheetjs.com/) library and a Google font from the internet, so it needs a connection to work.
- Because the repository is public on free GitHub accounts, don't commit spreadsheets with real people's names. You don't need to: choose your file on the live page each time.
