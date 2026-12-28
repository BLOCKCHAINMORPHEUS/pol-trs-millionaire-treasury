# Treasury calculator · Express prototype

A web interface and a small API for exploring the effect of repeated compounding. [View the source](index.js) · [Package manifest](package.json)

## Calculation

The handler for `POST /api/calculate` accepts an amount and a number of days. The current model compounds a fixed daily rate of 2.74%.

```text
finalAmount = principal × (1 + 0.0274) ^ days
multiplier  = finalAmount / principal
```

| Example input | Expected output |
| --- | --- |
| 100 units, 1 day | 102.74 units |
| 100 units, 2 days | 105.555076 units |

The handler falls back to 10 units and 365 days when parsed inputs are zero or missing. The rate is an illustrative assumption. It does not represent measured yield or a forecast.

## Development status

This is a source snapshot. The entry file contains non-JavaScript text before the imports. Run `node --check index.js` after cleaning up the file and before attempting startup. Validate inputs and add calculation tests before using the model in an application.
