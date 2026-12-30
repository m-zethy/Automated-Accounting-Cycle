# Automated Accounting Cycle (Google Sheets)

A spreadsheet that completes the accounting cycle from journal entries to the post-closing trial balance. You fill in four input sheets, and formulas build the ledgers, trial balances, worksheets, financial statements and closing entries.

It is made entirely with formulas, data validation and conditional formatting. There are no scripts or macros.

**[Make your own copy of the template](https://docs.google.com/spreadsheets/d/1WrfynXtyctHuOweRq7Uuel937d11t1xzO-KGWj2EtPQ/edit?usp=sharing)** (Ver. 0.2, beta)

> **For learning only.** This was made to help accounting students check their activities. It is not meant for keeping the books of a real business.

## Background

I built this for someone special to me, an accounting student who often stayed up all night to finish her activities. One time, she was still awake past 6 AM. I wanted to shorten the time she spent checking whether her journal entries were correct, so I made something that does the rest of the cycle.

I built it alone, and she helped me understand the accounting logic behind it. It started in Excel, then moved to Google Sheets because that was easier to share.

## Features

- Four input sheets, with every other sheet filled in by formulas
- Separate versions for service and merchandising businesses
- **CORRECT / WRONG** checks on totals across the cycle
- Account titles checked against your own chart of accounts
- Two worksheet methods: journaling and closing
- An instruction manual inside the spreadsheet

## Supported Business Types

Both versions are for a business with one owner, using a capital and a withdrawals account.

| | Service (SOB tabs, green) | Merchandising (MB tabs, blue) |
|---|---|---|
| Earns from | Services | Buying and selling goods |
| Income Statement | Revenues less expenses | Net sales, cost of goods sold, gross profit, then expenses |
| Inventory | None | Periodic method, using Purchases and an ending inventory count |

## Accounting Workflow

```
Chart of Accounts
      ↓
Beginning Balance + Journal Entries
      ↓
Ledger → Unadjusted Trial Balance
      ↓
Adjusting Entries
      ↓
Adjusted Ledger → Adjusted Trial Balance
      ↓
Worksheet
      ↓
Income Statement → Changes in Equity → Balance Sheet
      ↓
Closing Entries → Post-Closing Trial Balance → next Beginning Balance
      └→ Reversing Entries
```

| Step | Sheet | Type | What it does |
|---|---|---|---|
| 1 | Account Titles | **Input** | Lists your accounts, with a category and type for each |
| 2 | Beginning Balance | **Input** | Holds last period's post-closing balances; leave it blank for a new business |
| 3 | Journal Entries | **Input** | Records the period's transactions |
| 4 | Ledger | Output | Shows every account's balance; choose an account to see its debits and credits |
| 5 | Unadjusted Trial Balance | Output | Checks that debits equal credits |
| 6 | Adjusting Entries | **Input** | Records end-of-period adjustments |
| 7 | Adjusted Ledger and Adjusted Trial Balance | Output | Repeats steps 4 and 5 with the adjustments |
| 8 | Worksheet (Journaling and Closing) | Output | Sorts balances into Income Statement and Balance Sheet columns |
| 9 | Income Statement | Output | Shows the net profit or loss |
| 10 | Changes in OE | Output | Shows the owner's ending capital |
| 11 | Balance Sheet | Output | Checks that assets equal liabilities plus equity |
| 12 | Closing Entries | Output | Closes the temporary accounts |
| 13 | Reversing Entries | Output | Reverses adjustments such as accrued salaries and interest |
| 14 | Post-Closing Trial Balance | Output | Gives the balances to start the next period |

## How to Get the Template

Google Sheets files don't work like source code. The template lives in Google Drive, and this repository holds its documentation, sample data and screenshots.

1. Sign in to a Google account.
2. Open the [copy link](https://docs.google.com/spreadsheets/d/1WrfynXtyctHuOweRq7Uuel937d11t1xzO-KGWj2EtPQ/copy) and click **Make a copy**.
3. Work only in your copy.

**Your data stays private.** The copy is saved in your own Google Drive. I can't see it, and your changes don't affect the original. Nobody else can open it unless you share it.

You can also [view the template](https://docs.google.com/spreadsheets/d/1WrfynXtyctHuOweRq7Uuel937d11t1xzO-KGWj2EtPQ/edit?usp=sharing) without copying it. Please don't put personal or business information in comments there, because others can read them.

**For Excel:** open your copy and choose **File → Download → Microsoft Excel (.xlsx)**. I haven't tested the current version in Excel, so some formulas may not work there.

## How to Use It

Choose the **SOB** tabs for a service business or the **MB** tabs for merchandising. Type only inside the **red-bordered** areas.

1. Clear the example entries from the input sheets.
2. Fill in **Account Titles** first. The other sheets only accept titles from this list.

   | Type | Meaning for assets and liabilities |
   |---|---|
   | 1 | Current |
   | 2 | Current, contra account |
   | 3 | Non-current |
   | 4 | Non-current, contra account |

   For equity, revenue and expense accounts, start from the types already in the template.
3. Enter the **Beginning Balance**, if there is one.
4. Record the **Journal Entries**, then the **Adjusting Entries**. Don't indent the credit accounts, because the formulas need the exact title.
5. Check that each sheet says **CORRECT**. If one says **WRONG**, review your entries.
6. For the next period, use the Post-Closing Trial Balance as the new Beginning Balance.

For a merchandising business, also record these in Adjusting Entries: debit Income Summary and credit Merchandise Inventory for the beginning inventory, then do the opposite for the ending inventory.

## Sample Data

[`Accounting-Cycle-Sample-Data.xlsx`](sample-data/Accounting-Cycle-Sample-Data.xlsx) has one month of entries for two made-up businesses. Its first tab explains what to copy and where to paste it.

| Business | Type | Net profit | Total assets |
|---|---|---|---|
| Northlight Design Studio | Service | 146,500.00 | 753,500.00 |
| Harbor Lane Home Goods | Merchandising | 60,230.00 | 1,815,230.00 |

These results were calculated separately from the template, so you can use them to check it.

## Screenshots

*These show the practice exercises already in the template, not real businesses.*

### Input Sheets

**Chart of Accounts**
![Chart of accounts](screenshots/service/chart-of-accounts.png)

**Beginning Balance**
![Beginning balance](screenshots/merchandising/beginning-balance.png)

**Journal Entries**
![Journal entries](screenshots/service/journal-entries.png)

**Adjusting Entries**
![Adjusting entries](screenshots/service/adjusting-entries.png)

### Ledger and Worksheet
![Ledger](screenshots/service/ledger.png)
![Worksheet using the closing method](screenshots/service/worksheet.png)

### Financial Statements: Service
![Income statement](screenshots/service/income-statement.png)
![Changes in equity](screenshots/service/changes-in-equity.png)
![Balance sheet](screenshots/service/balance-sheet.png)

### Financial Statements: Merchandising
![Income statement](screenshots/merchandising/income-statement.png)

*Cost of Goods Sold and Gross Profit are wrong in this statement (see [Known Limitations](#known-limitations)).*

![Changes in equity](screenshots/merchandising/changes-in-equity.png)
![Balance sheet](screenshots/merchandising/balance-sheet.png)

## What I Learned

- How each step of the accounting cycle depends on the one before it
- How to build a complete system using only formulas, data validation and conditional formatting
- That formulas have a cost: the more I automated, the slower the spreadsheet became

That last one is why I decided to learn Google Apps Script, before another project took my attention.

## Known Limitations

**Merchandising Income Statement**

- **Cost of Goods Sold shows the wrong amount.** It repeats Total Purchases instead of subtracting ending inventory from the goods available for sale. In the screenshot it shows 648,980 but should be 664,980.
- Because of that, Gross Profit and Income from Sales Operation are also wrong. Net Profit is correct, so the check still says CORRECT.
- "Less: Operating Sales" should read "Less: Operating Expenses".

**General**

- The spreadsheet is slow and can crash on ordinary computers, because every change recalculates many formulas.
- There is no Cash Flow Statement yet. I have only built one of its two methods.
- Reversing Entries handles up to 15 transactions. Any more must be added by hand.
- The merchandising Post-Closing Trial Balance is titled "Adjusted Trial Balance".
- A CORRECT check means the totals agree. It can't tell whether you chose the right account.

## Future Improvements

- Fix the limitations above
- Finish the Cash Flow Statement
- Turn this into a downloadable application for accounting students that doesn't depend on Google Sheets

## Feedback and Contributions

You're welcome to modify this, improve it and share your version. To send feedback or report a problem, use the **FEEDBACK** and **BUG REPORT** buttons in the spreadsheet, which open a Google Form, or open an issue in this repository.

## License

Released under the [MIT License](LICENSE).
