The `OdinEventLog` component provides a display for log messages that may be provided by an Odin Control Adapter. 

## Properties

```tsx
import { OdinEventLog } from 'odin-react';
import type { Log } from 'odin-react';
```
### Interface: `Log extends ParamTree`
| Name | Type | Description |
| ---- | ---- | ----------- |
| timestamp | `string` | **Required** <br> The log message's timestamp, as any string that can initialise a `javascript Date Object` |
| message | `string` | **Required** <br> The Actual message of the log.
| level | `"debug" \| "info" \| "warning" \| "error" \| "critical"` | If provided, will set the level of the log, changing the way it gets rendered by the component. |

### Component Properties
|Name | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| events | `Log[]` |   | **Required** <br> A list of Logs, based on the above Interface, to initialise the Log Display |
| refreshRate | `number` | `1000` | Sets the number of milliseconds that the Log Display will look to refresh it's logs. |
| displayHeight | `CSSProperties.Height` | `"330px"` | The height of the box that displays the logs. |
| maxLogs | `number` | `500` | The maximum number of logs to display. If there are more available, the oldest will be truncated |
| getLatestLogs | `(timestamp: string) => Log[]` | | If provided, the Log Display will refresh it's log list by calling this method. *This method cannot be provided if `endpoint` has been provided.*|
| endpoint | `AdapterEndpoint_t` | | The endpoint that the Log Display can request logs from. *Cannot be provided if `getLatestLogs` has been instead.*|
| path | `string` | | The path to the logs on the Adapter's Parameter tree. Required if `endpoint` has been provided. *Cannot be provided if `getLatestLogs` has instead*