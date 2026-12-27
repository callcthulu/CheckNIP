# CheckNIP

These legacy Python scripts send tax identifiers to the Polish NIP or EU VIES service and put the results in pandas columns. The `v0.1` branch contains the SQL Server variants.

Use a separate Python environment with pandas and requests. Review the input block, proxy settings and service configuration before running either script. Both run their requests immediately, even when imported. Keep real inputs, credentials and outputs out of Git. Some example files and an old virtual environment are already tracked.

Each successful reply is decoded once. The existing tag extraction and optional VIES fields are unchanged. Test offline with synthetic XML and a simulated response before using an approved service connection.
