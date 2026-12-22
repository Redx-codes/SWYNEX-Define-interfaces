# Virtual Sensor Interface Specification

All data is synthetic practice data.

## Flow
Virtual sensor -> one record (CSV row or JSON object) -> validation check -> accepted or rejected -> alert decision

## Input record
| Field | Type | Unit | Required | Rule | Example |
|---|---|---|---|---|---|
| sample_id | Text | - | Yes | `SAMPLE-` plus 4 characters (11 in total), unique | SAMPLE-0001 |
| timestamp | Text (ISO 8601) | UTC | Yes | 20 characters, `YYYY-MM-DDTHH:MM:SSZ` | 2026-01-01T08:00:00Z |
| sensor | Text | - | Yes | `voltage`, `current` or `temperature` | voltage |
| value | Number | V, A or °C | Yes | Must be a number | 42 |
| threshold | Number | Same as value | Yes | Must be a number | 60 |
| status | Text | - | Yes | `open`, `pending` or `closed` | open |

## Units (assumed)
| Sensor | Unit |
|---|---|
| voltage | volt (V) |
| current | ampere (A) |
| temperature | degree Celsius (°C) |

## Example JSON record
```json
{"sample_id": "SAMPLE-0001", "timestamp": "2026-01-01T08:00:00Z", "sensor": "voltage", "value": 42, "threshold": 60, "status": "open"}
```

## Output fields
| Field | Meaning |
|---|---|
| unit | V, A or °C from the sensor name, otherwise INVALID |
| check | OK, or REJECT with the first rule that fails |
| alert | ALERT if value > threshold, NORMAL if value <= threshold, - if rejected |

## Error handling
A record with a missing or invalid field is rejected. Missing values are never filled in or replaced.

| Order | Check response |
|---|---|
| 1 | REJECT: missing field |
| 2 | REJECT: bad sample_id |
| 3 | REJECT: duplicate sample_id |
| 4 | REJECT: bad timestamp |
| 5 | REJECT: unknown sensor |
| 6 | REJECT: not a number |
| 7 | REJECT: bad status |
