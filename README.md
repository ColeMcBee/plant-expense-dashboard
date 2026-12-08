# Plant Operating Expense Analysis (FY2049)

An interactive dashboard of a manufacturing plant's operating expenses: 321 general-ledger lines across 19 cost centers and 12 months, about $26M of cash spend.

**[Open the live dashboard](https://colemcbee.github.io/plant-expense-dashboard/)**

> **Data anonymized for public view.** The company name, GL account codes, cost-center codes and dates have been replaced (shown as fiscal year 2049), and dollar amounts were adjusted with varying multipliers. Figures are illustrative; the patterns and conclusions reflect the real data.

## What it shows

- **Drill-down:** a pie chart and menu that go from expense category to GL account, then individual GL line, then month.
- **Cost centers:** cost centers ranked by spend, each one's mix by category and monthly trend, and a grid of cost center x category.
- **Month to month:** monthly spend stacked by category, the change from each month to the next, the GL accounts that moved most, and a grid of category x month showing seasonality.
- **Savings plan:** an analysis of where a $7.8M (about 29%) budget reduction could come from. It lists 16 cost-reduction levers, each sized against ledger costs, with adjustable assumptions, risk ratings and a sequencing plan. All of its figures are calculated live from the data.

## How it was built

1. Exported the plant's GL detail to Excel and reshaped it with **Power Query** (unpivoting monthly columns, mapping cost centers, removing total rows that would double-count).
2. Built pivot-table views in Excel to reconcile totals.
3. Turned it into a single dependency-free **HTML/JavaScript** page with hand-drawn SVG charts. It works offline and needs no install.

Depreciation (non-cash) is excluded by default, as in the source pivots, and can be toggled back on.

Analysis by Cole McBee.