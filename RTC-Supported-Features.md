### Supported features by RTC

| RTC      | Leap Year | INT 1Ah Alarm | INT 15h Wait  |
| ---      |:---       | :---------    | :---------    |
| MM58167  | No        | No <sup>*</sup> | No            |
| DS12x85  | Yes       | N/I           | N/I           |
| RP5C15   | Yes       | N/I           | N/I           |
| MSM5832  | Yes       | N/S           | N/I           |

- Yes - implemented and working
- No  - not supported by hardware
- N/S - possibly supported by RTC but not implemented on any known adapter cards
- N/I - possibly supported, not yet implemented

\* Alarms are supported on MM58167, however unavailable due to the need to use RAM registers for year storage