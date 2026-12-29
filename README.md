# pehle-scan-data

Public data for the Pehle Scan app's "Where to Buy / Avoid" city screen.

- `city-data.json`: schema_version 1, with `updated_at`. Contains only public, sourced entries (official or reputable news enforcement records with date and source link, and official trusted places). No personal or private data.
- The app fetches: https://raw.githubusercontent.com/tirathgrewal100/pehle-scan-data/main/city-data.json
- Regenerate with `scripts/build-city-data.py` in the Pehle Scan app repository.

- `nsq-drugs.json`: official CDSCO NSQ and spurious drug alerts (drug, batch, manufacturer as stated by CDSCO, month, source URL). Used by the Pehle Scan "Medicine batch check". Regenerate with `scripts/build-nsq-data.py` in the Pehle Scan app repository.
