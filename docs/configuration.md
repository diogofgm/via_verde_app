---
layout: default
title: Configuration
nav_order: 5
---
# Configuration

## Splunk

- Create a new index (for example `viaverde`) to hold Via Verde data, or choose an existing one.
- Upload the file, or configure a new monitor input.
- Select the sourcetype that matches the file.
- Select your destination index.

### Emailed CSV

{: .important }
> `via_verde` was deprecated on 2019-04-03. It still parses timestamps as DD-MM-YYYY.

- For statements from 2019 onward (dates `YYYY-MM-DD`), select `viaverde:csv:2019`.
- For older statements (dates `DD-MM-YYYY`), select `via_verde`.

Both names are renamed to `viaverde:csv` at search time. `viaverde:csv` itself is not shown in the sourcetype picker (`pulldown_type = false`).

### Downloaded CSV

- Select `via_verde_download`.

### Monitoring log files

`inputs.conf` ships a commented monitor example. It points at `index = viaverde` and `sourcetype = via_verde`. Use the sourcetype that matches the file instead of the example's deprecated name.

## Via Verde app

- Open the Via Verde app.
- In Splunk Settings > Advanced Search > Search Macros, edit `via_verde_index`.
- Replace `viaverde` with the index name you created to hold your data.

The packaged default is `index=viaverde`.
