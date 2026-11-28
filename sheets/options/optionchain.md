---
title: OPTIONCHAIN
description: The OPTIONCHAIN formula fetches a current or end-of-day historical option chain into your spreadsheet. See the syntax, samples and data availability.
sidebar_position: 3
sidebar_custom_props:
  badge: h
---

Fetches a current option chain, or the end-of-day option chain of a past trading day, from Market Data.

## Video Tutorial
<iframe width="100%" height="503" src="https://www.youtube.com/embed/Pwnsp5SsU3M" title="How To View and Filter The Options Chain" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## Sample Usage
```excel-formula
=OPTIONCHAIN("AAPL","all","1/17/2025")
=OPTIONCHAIN("AAPL","side,strike,bid,ask,","1/17/2025")
=OPTIONCHAIN("AAPL","all,noheaders","60 DTE","150,160")
=OPTIONCHAIN("AAPL","all","60 DTE","100-200","calls")
=OPTIONCHAIN("AAPL","strike,bid,ask","12/01/2026 to 12/31/2026","200-250","puts")
```
### Historical Chains
```excel-formula
=OPTIONCHAIN("AAPL","strike,bid,ask","45 DTE","200-250","puts","2026-09-01")
=OPTIONCHAIN("AAPL",,,,,"last session")
=OPTIONCHAIN(A2,"strike,bid,ask","45 DTE","200-250","puts",B2)
```

## Syntax
```excel-formula
=OPTIONCHAIN(underlying symbol, [attributes], expiration date, [strikes], [filters], [as of])
```

- **underlying symbol** _(REQUIRED)_ Use the stock, etf, or underlying index symbol.
- **attributes** _(OPTIONAL "all" by default)_ Use one or more of the following attributes; seperate multiple attributes with commas:
  - "symbol" - The OCC option symbol.
  - "underlying" - The underlying symbol.
  - "expiration" - The option's expiration date.
  - "side" - Call or put.
  - "strike" - The option's strike price.
  - "first traded" - The date this option first began to trade.
  - "dte" - Days to expiration: the calendar days until the option expires, counted from today on a current quote and from the quote date on a historical one.
  - "date", "updated" - The date and time of the quote.
  - "bid" – The bid price of the option.
  - "bid size" – The quantity of contracts offered at the bid price.
  - "mid", "price", "mark" – The midpoint price of the option.
  - "ask" – The ask price of the option.
  - "ask size" – The quantity of contracts offered at the ask price.
  - "last" – The last price of the option. Depending on the liquidity of the symbol, the last traded price could have occurred one second ago or one day ago.
  - "open interest" – The number of open contracts. Open interest is published once per trading day, before the open, and does not change intraday. On a historical request it is the figure settled out of the previous session, so it lags every other field in the row by one session.
  - "volume" – The number of contracts negotiated during the day.
  - "in the money" – Will return TRUE if the option contract was in the money at the time of the quote or FALSE if the contract was not in the money at the time of the quote.
  - "intrinsic value" - The intrinsic value of the option, if any.
  - "extrinsic value" - The extrinsic or time value of the option.
  - "underlying price" – The price of the underlying security at the time of this option quote.
  - "iv", "implied volatility" - The implied volatility of the option.
  - "delta" - The delta of the option.
  - "gamma" - The gamma of the option.
  - "theta" - The theta of the option.
  - "vega" - The vega of the option.
  - "all" – Returns all values.
  - "noheaders" – Returns values without column headers.
  - "bsm", "bjs", "crr", "baw" - The pricing model of the implied volatility and the greeks on a historical chain (with an **as of** date; paid plans only). Without one, American-style contracts use Bjerksund-Stensland and European-style contracts use Black-Scholes-Merton. See [How to Choose an Option Pricing Model](https://www.marketdata.app/education/options/option-pricing-models/) for how the models differ and how to choose one.
- **expiration date** - _(OPTIONAL)_ - The expiration date of the option chain, or a range of expiration dates. Options from the selected expirations will be returned. If no value is specified, the next monthly expiration will be used.
  - "date" - A single date in YYYY-MM-DD or MM/DD/YYYY format enclosed between quotes.
  - \[date cell reference] - A cell reference to a date in Sheets.
  - "dte _number_" - Days to expiry. Return the expiration date most closely matching the indicated number. For example, if today was Jan 1 and you used a DTE of 45, the expiration closest to Feb 15 would be selected. With an **as of** date, the days are counted from that date instead of today.
  - "_date_ to _date_" - A range of expiration dates. Returns every expiration from the first date through the second, both included. Example: `"12/01/2026 to 12/31/2026"`. For a range of days to expiration, use a dash instead: `"30-60 DTE"`.
  - "from _date_", "to _date_" - Every expiration from that date on, or up to that date. Example: `"from 12/01/2026"`.
  - A date range with a missing date, or with more than two dates, returns an error.
  - The expiration date is always the contract's expiration, never the quote date. To see a chain as it was on a past day, use **as of**.
- **strikes** _(OPTIONAL)_ – Limit the strikes returned from the option chain formula to only the specified strikes or deltas. The formula will assume strikes for numbers greater than 1 and deltas for numbers less than 1 or when the word `delta` is placed before the number(s).
  - \[number] - A single number or a cell reference to a number. Example: `150`
  - \[decimal] - A decimal number will be interpreted as a delta value to be matched and the formula will return the strike that most closely matches the delta provided. Example: `.60`
  - \[range of numbers] - A range of strikes falling between two numbers. Example: `"100-200"`
  - \[range of decimals] - A range of deltas falling between two decimals. Example: `".50-.60"`
  - "delta \[number]" - Use a single number for delta or a cell reference to a number. Example: `"delta .60"`
  - \{array of numbers\} - Use a one column array containing each strike or a cell reference to the array. Example: `{1;2;3;4}`
  - \{array of decimals\} - Use a one column array containing each delta or a cell reference to the array. Example: `{.50;.60;.70;.80}`
  - "string of numbers" - Seperate multiple strikes with commas. Example: `"150,160,170"`
  - "string of decimals" - Seperate multiple deltas with commas. Example: `".50,.60.,70"`
  - "logical expression" - A logical expression. Example: `"<200 delta <.50"`
  - "limit \[number]" - Limit the output to \[number] strikes closest to the money. Example: `"limit 4"`
- **filters** _(OPTIONAL)_ – Use specific keywords to further filter the option chain.
  - "call", "calls" - Only return calls.
  - "put", "puts" - Only return puts.
  - "itm", "in the money" - Only return in the money options.
  - "otm", "out of the money" - Only return out of the money options.
  - "nonstandard", "non-standard" - Include non-standard contracts in the optionchain output.
- **as of** _(OPTIONAL)_ – The quote date. Leave it out for the current chain, or give one past trading day to get that day's end-of-day chain. See [Working With Historical Chains](#working-with-historical-chains).
  - _(omitted)_ or "current" - The current chain, the same as a formula without this parameter.
  - "date" - A single date in YYYY-MM-DD or MM/DD/YYYY format enclosed between quotes.
  - \[date cell reference] - A cell reference to a date in Sheets.
  - "last session" - The last closed market session. See [Relative Dates and Times](/sheets/dates-and-times#relative-dates-and-times).
  - "yesterday" - The calendar day before today. If that day was a weekend or a market holiday, the formula returns an error, so "last session" is usually the better choice.
  - An empty cell or `""` returns an error, not the current chain. To switch a sheet between current and historical chains with one cell, write "current" in it.

## Usage Information

### Data Availability

Without an **as of** date, the `OPTIONCHAIN` function fetches current option chain data. The type of data you receive depends on your user type and OPRA entitlement. This may include real-time data, 15-minute delayed data, or historical data, depending on the plan or access level. To get real-time options data, users need to sign the OPRA agreement.

| User Type        | OPRA Entitlement | Data Type              |
|------------------|------------------|------------------------|
| Non-Professional | ✅               | Real-time              |
| Non-Professional | ❌               | 15-min delayed         |
| Professional     | ✅               | 15-min delayed         |
| Professional     | ❌               | Historical (1 day old) |
| Unknown          | Any              | Historical (1 day old) |

### Working With Historical Chains

With an **as of** date, `OPTIONCHAIN` returns the chain as it closed on that trading day.

- Only end-of-day chains are available. There are no intraday snapshots, and only one date per formula.
- The columns are the same as for a current chain.
- Open interest is the figure settled out of the previous session, as described under the "open interest" attribute.
- A date in the future, a weekend or a market holiday returns an error, and so does today's date while the market is open. After the close, today's chain is available as soon as its end-of-day data is published; until then the formula returns a "not available yet" error.
- A relative date such as "last session" is resolved when the formula calculates. It updates when the sheet is refreshed or a referenced cell changes, not on its own as days pass.
- Historical data is subject to your plan's limits. [Learn more about plan limits](/account/plan-limits).

:::info[What are entitlements?]
Entitlements are permissions granted by exchanges that allow access to their data. To get real-time options data, users need to sign the [OPRA agreement](/account/entitlements). [Learn more about entitlements](/account/entitlements).
:::

## Notes

- All parameters must be enclosed in quotation marks or be references to cells containing text.
- Dates and times are returned in the same timezone of the exchange.