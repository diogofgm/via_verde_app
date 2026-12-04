---
layout: default
title: Troubleshooting
nav_order: 7
---
# Troubleshooting

## CSV format

Emailed statements are semicolon-separated, ISO-8859-1, with the header on line 8. A file whose header is not on line 8 will not line up with the indexed extraction.

Dates in files from 2019 onward are `YYYY-MM-DD`. Older emailed files are `DD-MM-YYYY`. Selecting `via_verde` for a 2019 file parses the timestamp with the old format.

## Empty dashboards

Dashboards search the index named by the `via_verde_index` macro. The packaged macro is `index=viaverde`. If the file was indexed somewhere else and the macro was not edited, the panels stay empty.

Toll, parking, and purchase panels also filter on `service`. On `viaverde:csv`, `service` is the output of the `via_verde_services` lookup on `service_id`. The packaged lookup includes `Portagens`, `Parques de Estacionamento`, and `Estacionamento de Rua`. It does not include `Transacção Via Verde`, which is the value the purchase panels filter on.

Parking duration panels read `entry_date` and `exit_date` with `%d-%m-%Y;%H:%M` only. A 2019 file stores those fields as `YYYY-MM-DD;%H:%M`, so those panels do not get a duration. The `duration` field calculated on `viaverde:csv` accepts both formats.

## Data model

The data model only includes events whose sourcetype matches `via_verde*`. Emailed events are searched as `viaverde:csv`, so they are not in the model. Downloaded events (`via_verde_download`) are.

The configurations view lists inputs whose sourcetype matches `via_verde*`. An input set to `viaverde:csv` or `viaverde:csv:2019` is not listed.
