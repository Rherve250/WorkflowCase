## baseline-raw

| Run        | Total     | Install | Lint/Type | Unit | Integr. | E2E    | Build | Peak RAM | Peak disk | Result |
| :--------- | :---:     | :-----: | :-------: | :--: | :-----: | :-:    | :---: | :------: | :-------: | :----: |
| 1          | 166s      | 14s     | 13s       | 6s   | 43s     | 47s    | 10s   | 2705 MB  | 2856 MB   | success |
| **Median** | 166s      | 14s     | 13s       | 6s   | 43s     | 47s    | 10s   | 2705 MB  | 2856 MB   | 1/1 pass |

## a-raw

| Run        | Total     | Install | Lint/Type | Unit | Integr. | E2E    | Build | Peak RAM | Peak disk | Result |
| :--------- | :---:     | :-----: | :-------: | :--: | :-----: | :-:    | :---: | :------: | :-------: | :----: |
| 1          | 166s      | 14s     | 13s       | 6s   | 43s     | 47s    | 10s   | 2705 MB  | 2856 MB   | success |
| **Median** | 166s      | 14s     | 13s       | 6s   | 43s     | 47s    | 10s   | 2705 MB  | 2856 MB   | 1/1 pass |

## b-raw

| Run        | Total     | Install | Lint/Type | Unit | Integr. | E2E    | Build | Peak RAM | Peak disk | Result |
| :--------- | :---:     | :-----: | :-------: | :--: | :-----: | :-:    | :---: | :------: | :-------: | :----: |
| 1          | 168s      | 15s     | 15s       | 6s   | 48s     | 48s    | 13s   | 2577 MB  | 1255 MB   | success |
| **Median** | 168s      | 15s     | 15s       | 6s   | 48s     | 48s    | 13s   | 2577 MB  | 1255 MB   | 1/1 pass |

## c-raw

| Run        | Total     | Install | Lint/Type | Unit | Integr. | E2E    | Build | Peak RAM | Peak disk | Result |
| :--------- | :---:     | :-----: | :-------: | :--: | :-----: | :-:    | :---: | :------: | :-------: | :----: |
| 1          | 315s      | 21s     | 20s       | 9s   | 57s     | 49s    | 18s   |          |           | success |
| 2          | 325s      | 21s     | 19s       | 9s   | 46s     | 55s    | 16s   |          |           | success |
| **Median** | 320s      | 21s     | 19.5s     | 9s   | 51.5s   | 52s    | 17s   |          |           | 2/2 pass |

### Artifact transfer

| Metric | Value |
| :----- | ----: |
| Artifact upload (s) | 11s |
| Artifact download (s) | 28.5s |
| Artifact extraction (s) | 13s |
| Total artifact transfer + extraction (s) | 52.5s |
