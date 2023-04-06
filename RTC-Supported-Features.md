### Supported features by RTC

| RTC      | Leap Year | INT 1Ah Alarm | INT 15h Wait  |
| :---     | :---:     | :---------:   | :---------:   |
| MM58167  | No        | No<sup>*</sup> | No<sup>*</sup> |
| DS12x85  | Yes       | TBD           | No<sup>**</sup> |
| RP5C15   | Yes       | TBD           | No<sup>**</sup> |
| MSM5832  | Yes       | N/S           | No<sup>**</sup> |
| MSM6242  | Yes       | TBD           | No<sup>**</sup> |

- Yes - implemented and working
- No  - not supported by RTC IC
- TBD - possibly supported, not yet implemented
- N/S - possibly supported by RTC but not implemented on any known adapter cards

\* Alarms/interrupts are supported on MM58167, however unavailable due to the need to use RAM registers for year storage

\** Microseconds not supported for interrupts