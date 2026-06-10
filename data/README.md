# Data

The raw dataset is **synthetic and not included** in this repository.
To run the notebook, place two CSV files in a `source/` folder at the repo root:

## `source/ab_test_task_historical_data.csv` (pre-test baseline)
| column | description |
|---|---|
| `id_user` | user id |
| `date_reg` | registration timestamp (UTC) |
| `date_first_payment` | first-payment timestamp, or empty if no payment |
| `date_spent_15_credits` | timestamp when user spent ≥15 credits, or empty |

## `source/ab_test_task_data.csv` (test period)
Same columns as above, plus:
| column | description |
|---|---|
| `date_reminder` | timestamp the reminder was shown, or empty |
| `match` | group assignment — `1` = test, `0` = control |
