# Debugging notes

## What the code does

`split_bill` in `src/bill_splitter.py` accepts a subtotal, a number of people, and an optional tip percentage. It first validates that `people` is a positive integer (rejecting booleans, non-integers, zero, and negative values), then converts the subtotal and tip percentage to `Decimal` values through `Decimal(str(...))` and rejects negative subtotals or tip percentages. It calculates the tip as `subtotal * tip_percent / 100`, adds it to the subtotal, and quantizes that total to cents with `ROUND_HALF_UP`. It then divides the quantized total by the number of people, quantizes that single share to cents with `ROUND_HALF_UP`, and returns `[share] * people` — the same rounded share repeated for every person, with no distribution of any remainder cents.

The visible tests in `tests/test_bill_splitter.py` establish only the zero case and input validation: a zero subtotal returns zero shares, invalid `people` values raise `ValueError`, and negative subtotal or tip values raise `ValueError`. They do not test a regular nonzero split and they do not check that the returned shares sum to the total.

## Baseline evidence

I ran the baseline command:

```text
python -m pytest -q
```

Result: 7 passed. This establishes that the existing visible tests pass before any change, but because those tests cover only the zero case and validation, a passing baseline does not establish that nonzero shares sum to the bill total.

## Hypothesis

The reported cent mismatch is caused by rounding one share and repeating it for everyone without distributing remainder cents. For example, splitting a $10.00 total among 3 people gives a quantized share of $3.33, and `[Decimal("3.33")] * 3` sums to $9.99, losing one cent compared with the $10.00 total. This hypothesis is falsifiable: if `split_bill("10.00", 3)` returns shares whose sum is $10.00, the hypothesis is wrong; if the sum is $9.99, it is confirmed.
