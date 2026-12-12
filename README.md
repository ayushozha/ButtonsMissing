# ButtonsMissing

[Watch the narrated replay](ButtonsMissing.mp4) · [Architecture and results](Architecture.md) · [Five recorded flights](flights.json)

This Space Race submission contains the Azure ground station, strategy and mission workers, local trajectory models, simulator flight programs and site controllers. The flight records show each orbit's low and high points in kilometres. All amounts are simulated.

## Check the system offline

From `ground-segment`, run `uv run --no-project --with-requirements requirements.txt python -m pytest -q`. No event credentials are needed. Optional database tests require a separate test database.

- `ground-segment/ground_segment/ingestor.py` records telemetry and handles gaps.
- `specialists.py` and `orchestrator.py` generate and review proposals.
- `writer.py`, `control_loop.py` and `missions.py` serialize dispatch and reconcile receipts.
- `astrokit/astrokit` contains the simulation models. `astrokit/flight_sw` contains onboard programs.

This public snapshot omits credentials, private logs, deployment settings and team history. Operator labels and weather presets have been anonymized. The replay uses recorded data and does not connect to the match.
