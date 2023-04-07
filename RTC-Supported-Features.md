### Supported features by RTC

| RTC      | Leap Year | INT 1Ah Alarm |
| :---     | :---:     | :---------:   |
| MM58167  | No        | No<sup>*</sup> |
| DS12x85  | Yes       | TBD           |
| RP5C15   | Yes       | TBD           |
| MSM5832  | Yes       | No<sup>**</sup>|
| MSM6242  | Yes       | TBD           |

- Yes - implemented and working
- No  - not supported by RTC IC
- TBD - possibly supported, not yet implemented

\* Alarms/interrupts are supported on MM58167, however unavailable due to the need to use RAM registers for year storage

\** Possibly supported by RTC but required interrupt not implemented on any known adapter cards