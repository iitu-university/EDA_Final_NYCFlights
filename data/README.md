# NYC departures and earlier airport weather

## Provenance and coverage

The two original files are byte-for-byte copies from the data directory of Michael Chow's [nycflights13 0.0.3 distribution](https://pypi.org/project/nycflights13/0.0.3/) (CC0). We retrieved them on 12 December 2026. The package distributes data from Hadley Wickham's [nycflights13](https://nycflights13.tidyverse.org/). The notebook needs no network access or installed data package.

- [Flight documentation and source](https://nycflights13.tidyverse.org/reference/flights.html). The US Bureau of Transportation Statistics supplied the on-time records. There are 336,776 scheduled departures with 19 fields, from 1 January to 31 December 2013 on the local calendar.
- [Weather documentation and source](https://nycflights13.tidyverse.org/reference/weather.html). The Iowa Environmental Mesonet provides ASOS observations. The [upstream aggregation code](https://github.com/tidyverse/nycflights13/blob/main/data-raw/weather.R) describes hourly processing. The bundled file has 26,115 airport-hours and 15 fields, from 01:00 on 1 January to 18:00 on 30 December 2013, New York time, with gaps.
- [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). No passenger names or crew identifiers are present. The tail number identifies aircraft and stays out of the models. Results describe groups of flights.

| Raw file | SHA-256 |
|---|---|
| [flights.csv.zip](flights.csv.zip) | `b6b5560eeae070d89916f5d6b7019179c07d97cef3a61db0887ca9cf78a7ad5d` |
| [weather.csv](weather.csv) | `5d1ea2548a3941eac0b4a9ca70805daa9fa49bbb711a0c7557b2bba0bd7c3f64` |

## Raw flight fields

The key uses `origin`, `time_hour`, `minute`, `carrier`, `flight` and `dest` together. The source marks unavailable values as `NA`. Local times stored as numbers may omit leading zeros. The observed value 2400 means midnight.

| Field | Type | Meaning |
|---|---|---|
| `year`, `month`, `day` | Integers | Scheduled departure date, local at the origin |
| `dep_time`, `sched_dep_time` | HHMM integers | Actual and planned departure clock readings at origin |
| `dep_delay` | Number | Actual departure minus schedule, minutes. Early departures have negative values |
| `arr_time`, `sched_arr_time` | HHMM integers | Actual and scheduled arrivals, local at destination |
| `arr_delay` | Number | Actual arrival minus schedule, minutes |
| `carrier` | Category | Airline code |
| `flight` | Identifier | Carrier's flight number |
| `tailnum` | Identifier | Aircraft registration |
| `origin` | Category | EWR (Newark), JFK (John F. Kennedy) or LGA (LaGuardia) |
| `dest` | Category | Destination airport code |
| `air_time` | Number | Time airborne, minutes |
| `distance` | Number | Airport-to-airport distance, miles |
| `hour`, `minute` | Integers | Local scheduled departure hour (0 to 23) and minute (0 to 59) |
| `time_hour` | UTC timestamp | Start of the hour containing scheduled departure |

## Raw weather fields

The key is `origin` together with `time_hour`. Calendar fields follow local time. Subtracting hours in UTC avoids ambiguous daylight-saving transitions.

| Field | Type | Meaning |
|---|---|---|
| `origin` | Category | Weather station at the departure airport |
| `year`, `month`, `day`, `hour` | Integers | Local observation date and hour |
| `temp`, `dewp` | Numbers | Air temperature and dew point, °F |
| `humid` | Number | Relative humidity, % |
| `wind_dir` | Number | Wind direction, degrees |
| `wind_speed`, `wind_gust` | Numbers | Wind and gust speeds, miles per hour |
| `precip` | Number | Precipitation in inches during the recorded hour |
| `pressure` | Number | Sea-level pressure, millibars |
| `visib` | Number | Visibility, miles |
| `time_hour` | UTC timestamp | Start of the recorded weather hour |

## Derived measures

| Field | Definition |
|---|---|
| `date`, `weekday` | Local schedule date and day number from Monday (0) to Sunday (6) |
| `issue`, `weather_hour` | For scheduled hour H, the prediction time is H minus one hour. Weather starts at H minus two hours. The analysis assumes the completed hourly data arrive by issue time |
| `match`, `wind_flag` | Whether the exact airport and earlier hour matched. The wind flag marks a speed above the 100 mph quality screen. The analysis masks that speed only |
| `wet`, `condition` | Positive precipitation gives 1 (Wet), zero gives 0 (Dry). An unmatched weather hour keeps a missing indicator and the Unknown category |
| `late` | 1 when observed delay reaches `LATE_MIN` (15 minutes by default), 0 below it, missing if no recorded delay |
| `scheduled`, `recorded`, `missing` | Number of schedules, known delay outcomes and unknown outcomes in a group |
| `late_pct`, `missing_pct` | Late count divided by recorded outcomes, or missing count divided by schedules, multiplied by 100 |
| `wet10`, `wind` | For each day of measured flights with matched weather, the wet proportion times ten and the mean of available earlier wind speeds in mph |
| `Prior`, `Schedule`, `Weather` | Predicted probabilities from the training share, the logistic schedule model, and the same model with earlier weather |
| `Brier`, `AP`, `AUC` | Mean squared probability error, average precision and area under the receiver operating characteristic curve |

The raw files stay unchanged. The notebook writes field profiles, the complete outlier review, regression influence data, figures and evaluation tables to `output/analysis/`.
