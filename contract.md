# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in
Twelve fields, sent in this order as `dataframe_split` columns, one row per return. All twelve are required (every input in `given/signature.json` has `"required": true`), and each is a double:

1. filing_status
2. wages_amt
3. taxable_interest_amt
4. other_income_amt
5. total_income
6. agi_amt
7. deduction_amt
8. deduction_missing
9. total_tax_amt
10. withholding_amt
11. tax_to_agi
12. deduction_to_agi

Each call sends the header `Authorization: Bearer <token>`, with the token read from the secret, and waits at most `TIMEOUT_SECONDS` (30 seconds).

## Back on success

Status code 200. The score is the first value of the `predictions` list in the JSON response (`r.json()["predictions"][0]`). It is `yes` or `no`, a relative risk indicator for training, never a finding about a taxpayer.

## Back on failure

`get_score` returns `"no score now"` and never raises in these cases:

* Refused: status code 401 or 403 (a missing or wrong token).
* Bad request: status code 400, or another 4xx (for example, a required field left out).
* No answer in time: no status code, because `requests.post` raises `Timeout` after `TIMEOUT_SECONDS`.
