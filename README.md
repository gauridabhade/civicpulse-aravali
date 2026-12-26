# Closure metrics

## Files
- `metrics.py` is the only module that calculates the five measures.
- `tests/test_metrics.py` checks the measures against hand-made rows.

## Metric definitions
1. **Volume:** total number of rows.
2. **Median time to close:** median elapsed hours from `created_at` to `closed_at` for closed rows with valid timestamps.
3. **90th percentile time to close:** nearest-rank P90 of those same elapsed times.
4. **Open backlog:** rows whose status is not `closed`.
5. **Share closed within allowed time:** percentage of valid closed rows completed within the supplied SLA. The denominator is valid closed rows.

Rows with missing or reversed timestamps are not used in duration/SLA calculations. They still count toward volume and, unless their status is `closed`, open backlog.

## Run the tests
From this folder:
```bash
python -m unittest discover -s tests -v
```

## Import into dashboard and report
Both the dashboard and report should import this function and display its returned values. Do not reimplement any of the five calculations in those files.

```python
from datetime import timedelta
from metrics import calculate_metrics

metrics = calculate_metrics(rows, allowed_time=timedelta(hours=48))
# Display metrics["volume"], metrics["median_time_to_close_hours"], etc.
```

Replace the example 48-hour SLA with the project's agreed allowed time. If the project has a different input column or status convention, map its rows to the three expected fields before calling this function; keep all metric calculations in `metrics.py`.
