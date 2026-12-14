## baseline-raw

| Run        | Total     | Install | Lint/Type | Unit | Integr. | E2E    | Build | Peak RAM | Peak disk | Result |
| :--------- | :---:     | :-----: | :-------: | :--: | :-----: | :-:    | :---: | :------: | :-------: | :----: |
| 1          | 202s      | 17s     | 17s       | 8s   | 58s     | 59s    | 11s   | 2770 MB  | 2857 MB   | success |
| 2          | 261s      | 23s     | 22s       | 10s  | 61s     | 70s    | 16s   | 2765 MB  | 2859 MB   | success |
| 3          | 220s      | 15s     | 15s       | 6s   | 45s     | 49s    | 12s   | 2778 MB  | 2747 MB   | success |
| 4          | 207s      | 15s     | 16s       | 6s   | 44s     | 48s    | 10s   | 2745 MB  | 2747 MB   | success |
| 5          | 228s      | 21s     | 20s       | 10s  | 63s     | 68s    | 14s   | 2660 MB  | 2859 MB   | success |
| **Median** | 220s      | 17s     | 17s       | 8s   | 58s     | 59s    | 12s   | 2765 MB  | 2857 MB   | 5/5 pass |

## a-raw

| Run        | Total     | Install | Lint/Type | Unit | Integr. | E2E    | Build | Peak RAM | Peak disk | Result |
| :--------- | :---:     | :-----: | :-------: | :--: | :-----: | :-:    | :---: | :------: | :-------: | :----: |
| 1          | 215s      | 12s     | 15s       | 6s   | 45s     | 48s    | 10s   | 2743 MB  | 2494 MB   | success |
| 2          | 203s      | 16s     | 18s       | 7s   | 58s     | 56s    | 12s   | 2785 MB  | 2605 MB   | success |
| 3          | 210s      | 14s     | 17s       | 7s   | 51s     | 53s    | 12s   | 2807 MB  | 2605 MB   | success |
| 4          | 229s      | 18s     | 22s       | 9s   | 61s     | 69s    | 14s   | 2701 MB  | 2606 MB   | success |
| 5          | 185s      | 15s     | 16s       | 7s   | 52s     | 52s    | 11s   | 2669 MB  | 2604 MB   | success |
| **Median** | 210s      | 15s     | 17s       | 7s   | 52s     | 53s    | 12s   | 2743 MB  | 2605 MB   | 5/5 pass |

## b-raw

| Run        | Total     | Install | Lint/Type | Unit | Integr. | E2E    | Build | Peak RAM | Peak disk | Result |
| :--------- | :---:     | :-----: | :-------: | :--: | :-----: | :-:    | :---: | :------: | :-------: | :----: |
| 1          | 174s      | 18s     | 22s       | 9s   | 54s     | 69s    | 12s   | 2514 MB  | 1256 MB   | success |
| 2          | 157s      | 12s     | 22s       | 10s  | 74s     | 46s    | 12s   | 2493 MB  | 1254 MB   | success |
| 3          | 169s      | 14s     | 15s       | 6s   | 47s     | 64s    | 16s   | 2560 MB  | 1255 MB   | success |
| 4          | 178s      | 15s     | 16s       | 6s   | 46s     | 49s    | 13s   | 2638 MB  | 1255 MB   | success |
| 5          | 203s      | 22s     | 17s       | 7s   | 60s     | 65s    | 11s   | 2384 MB  | 1255 MB   | success |
| **Median** | 174s      | 15s     | 17s       | 7s   | 54s     | 64s    | 12s   | 2514 MB  | 1255 MB   | 5/5 pass |

## c-raw

| Run        | Total     | Install | Lint/Type | Unit | Integr. | E2E    | Build | Peak RAM | Peak disk | Result |
| :--------- | :---:     | :-----: | :-------: | :--: | :-----: | :-:    | :---: | :------: | :-------: | :----: |
| 1          | 315s      | 13s     | 14s       | 6s   | 62s     | 51s    | 17s   |          |           | success |
| 2          | 187s      | 19s     | 20s       | 8s   | 47s     |        |       |          |           | unknown |
| 3          | 296s      | 18s     | 16s       | 7s   | 63s     | 55s    | 11s   |          |           | success |
| 4          | 295s      | 15s     | 16s       | 6s   | 65s     | 49s    | 15s   |          |           | success |
| 5          | 310s      | 19s     | 17s       | 7s   | 48s     | 50s    | 18s   |          |           | success |
| **Median** | 296s      | 18s     | 16s       | 7s   | 62s     | 50.5s  | 16s   |          |           | 4/5 pass |

### Artifact transfer

| Metric | Value |
| :----- | ----: |
| Artifact upload (s) | 9s |
| Artifact download (s) | 23s |
| Artifact extraction (s) | 13s |
| Total artifact transfer + extraction (s) | 44s |
