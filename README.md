# challenges

Interview questions and coding challenges worth remembering.

## Features

- **advent-of-code-2019**: days 1 and 2 of Advent of Code 2019, with their inputs.
- **bubble-sort**: sort a list by bubble sort.
- **compress-string**: compress a string with counts of repeated characters: `AAAABBBCCA` becomes `4A3B2C1A`.
- **decode-roman-numerals**: decode a Roman numeral into a decimal number.
- **function-runtime**: given nested functions and their runtimes, give each function's runtime without that of the functions it calls: `f1: 200, f2: 100, f3: 50` becomes `f1: 100, f2: 50, f3: 50`.
- **merge-sort**: sort a list by merge sort.
- **pascals-triangle**: print Pascal's triangle to a given number of rows.
- **random-number-generator**: print an integer from a given range.

## Development

Needs Node, and Python for `random-number-generator`.

```bash
node bubble-sort/index.js
node compress-string/javascript/index.js
python3 random-number-generator/python/index.py
```

## Architecture

One directory per challenge, holding its solution as `index.js`, or in a directory per language such as `javascript/`.
