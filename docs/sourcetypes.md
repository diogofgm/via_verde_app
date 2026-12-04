---
layout: default
title: Sourcetypes
nav_order: 6
---
# Sourcetypes

Assign the sourcetype on the upload or the monitor input. `via_verde` and `viaverde:csv:2019` are renamed to `viaverde:csv` at search time. Search-time field extractions and lookups for those events are the ones on `viaverde:csv`. Index-time settings (timestamp, charset, indexed CSV extraction) stay on the sourcetype that was assigned at input time.

| Sourcetype | Description |
| ---------- | ----------- |
| viaverde:csv | Emailed Via Verde CSV. Holds the search-time fields, the duration calculation, and the lookups. Not listed in the sourcetype picker. |
| viaverde:csv:2019 | Emailed CSV since 2019. Dates are `YYYY-MM-DD`. Listed in the picker. Renamed to `viaverde:csv`. |
| via_verde | Deprecated 2019-04-03. Emailed CSV with dates `DD-MM-YYYY`. Listed in the picker. Renamed to `viaverde:csv`. |
| via_verde_download | CSV downloaded from Via Verde. English column names. Not renamed. |

## Fields

Emailed files are semicolon-separated, ISO-8859-1, with the header on line 8. Commas in numeric fields are rewritten to dots at index time.

`viaverde:csv` extracts `identifier`, `license_plate`, `mb_ref`, `entry_date`, `entry_point`, `exit_date`, `exit_point`, `value`, `discount`, `tax`, `provider_id`, `service_id`, `payment`, and `card`.

It fills an empty `entry_point` from `exit_point`, and an `entry_date` of `;` from `exit_date`. It calculates `duration` in seconds from `entry_date` and `exit_date`, accepting both `%Y-%m-%d;%H:%M` and `%d-%m-%Y;%H:%M`.

| Lookup | Match | Output |
| ------ | ----- | ------ |
| via_verde_services | service_id | service |
| via_verde_providers | provider_id | provider |
| via_verde_locations | entry_point | entry_lat, entry_lon |
| via_verde_locations | exit_point | exit_lat, exit_lon |

`via_verde_identifiers` and `via_verde_tolls` are packaged lookup files. `props.conf` does not apply them.

`via_verde_download` aliases the English headers: `Entry Point` to `entry_point`, `Entry Date` to `entry_date`, `Exit Point` to `exit_point`, `Exit Date` to `exit_date`, `License Plate` to `license_plate`, `OBU` to `identifier`, `Contract Number` to `contract_number`, `Payment Date` to `payment_date`, `Value` to `value`, and `Transaction Points` to `transaction_points`. Timestamps use `Entry Date` with `%Y-%m-%d %H:%M:%S`.

## Data model

The Via Verde data model root constraint is `sourcetype=via_verde*`. After the search-time rename, emailed events are sourcetype `viaverde:csv`, which does not match that constraint. `via_verde_download` does.

The app does not ship `eventtypes.conf` or `tags.conf`. `.splunkbase` declares CIM 4.x, and `app.manifest` sets `commonInformationModels` to null.
