A simple container that allows for grouping of elements under a common header, visually separating them from other elements.

If no title is provided, then the card will render only the Card Body.


## Properties

```tsx
import { TitleCard } from 'odin-react';
```

|Name   | Type        | Default | Description |
| ---   | ----        | ------- | ----------- |
| title | `ReactNode` |         | Whatever string or JSX to show in the Card Header. If this is left undefined, no header will be rendered. |

## Example
```tsx

<TitleCard title="Test Title">
    Example Text. This can be plain text and/or additional JSX components.
</TitleCard>
```