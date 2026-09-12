# Creating a New Widget

Create a new widget by extending the `Superiod` class:

```js
import { Superiod } from "./superiod/superiod.js";

class CardWidget extends Superiod {
  constructor( options = {} ) {
    super( {
      ...options,
      type: "article",
      style: "card",
    } );
  }
}
```

Define the widget's style with `Superiod.define()`:

```js
Superiod.define( "card", {
  base: {
    display: "block",
    padding: "1rem",
    border: "1px solid #ddd",
    borderRadius: "8px",
    backgroundColor: "white",
  },
} );
```

Use the widget in your application:

```js
const card = new CardWidget( {
  label: "Hello from Superiod",
} );

document.querySelector( "#app" ).appendChild( card.render() );
```

### Complete Example

```js
import { Superiod } from "./superiod/superiod.js";

Superiod.define( "card", {
  base: {
    display: "block",
    padding: "1rem",
    border: "1px solid #ddd",
    borderRadius: "8px",
    backgroundColor: "white",
  },
} );

class CardWidget extends Superiod {
  constructor( options = {} ) {
    super( {
      ...options,
      type: "article",
      style: "card",
    } );
  }
}

const card = new CardWidget( {
  label: "This is a custom widget.",
} );

document.querySelector( "#app" ).appendChild( card.render() );
```

The `Superiod` base class provides common widget functionality, including:

- Style management
- DOM rendering
- Event handling with `.on()` and `.off()`
- Label updates with `.setLabel()`
- Element attributes and configuration options