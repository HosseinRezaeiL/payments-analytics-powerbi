# Data preparation log

Full-dataset column profiling was used to verify every table (row counts, distinct counts, 0 errors).

| Table | Issue found | Fix | Chapter |
|---|---|---|---|
| fact_transactions | Merchant IDs are 19-digit numbers | Stored as text to keep keys exact | 2 |
| fact_transactions | Amount stored with a $ sign, negatives for refunds | Converted to a numeric type | 2 |
| fact_transactions | Zip, city and state duplicate merchant data | Removed from the fact table | 2 |
| fact_settlement | 4,217 blank settlement dates | Kept as nulls: they are failed settlements | 2 |
| dim_security_user_region | Headers not promoted | Used first row as headers | 2 |
| dim_sd254_cards | Card number and CVV look sensitive | Removed | 2 |
| dim_sd254_users | Address-style columns not needed | Removed | 2 |
| fact_DeclineReason | derived columns, the refund assumption | made new query refenced from fact_transactions | 3 |
| fact_FX | derived columns | changed columns format and removed blank rows | 3 |

## Verification
| Check | Result |
|---|---|
| fact_transactions rows | 2,189,858 |
| TxnID unique | Yes |
| Distinct merchants | 25,035 |
| Errors in any column | 0 |