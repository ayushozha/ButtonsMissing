# ButtonsMissing

[Watch the narrated replay](ButtonsMissing.mp4) · [Strategy, architecture and results](Architecture.md) · [Five recorded flights](flights.json)

This Space Race submission contains the Azure ground station, strategy and mission workers, local trajectory models, simulator flight programs and site controllers. The flight records show each orbit's low and high points in kilometres. All amounts are simulated.

## Strategy in the code

- [Launch readiness](ground-segment/ground_segment/readiness.py) checks the cash reserve and estimates how many ticks of revenue would cover the kit.
- [Station controller](astrokit/flight_sw/site_payload_leo.py) balances computing, battery life and temperature.
- [Repair specialist](ground-segment/ground_segment/specialists.py) flags damaged assemblies. A repair proposal alone does not confirm that repairs are available at the station.

## Check the system offline

From `ground-segment`, run `uv run --no-project --with-requirements requirements.txt python -m pytest -q`. No event credentials are needed. Optional database tests require a separate test database.

- `ground-segment/ground_segment/ingestor.py` records telemetry and handles gaps.
- `specialists.py` and `orchestrator.py` generate and review proposals.
- `writer.py`, `control_loop.py` and `missions.py` serialize dispatch and reconcile receipts.
- `astrokit/astrokit` contains the simulation models. `astrokit/flight_sw` contains onboard programs.

This public snapshot omits credentials, private logs, deployment settings and team history. Operator labels and weather presets have been anonymized. The replay uses recorded data and does not connect to the match.

The demo combines recorded company portal screens with illustrative NASA footage of Artemis launch operations, stage separation and solar array testing. Financial projections are labeled separately from recorded results.
