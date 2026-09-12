# What is Superiod.js
Superiod is a lightweight, composable UI library for vanilla JavaScript. It provides reusable widgets, style registration, dynamic script loading, event handling, and simple API utilities without requiring a framework.

## Features

- Built-in Reusable `ButtonWidget`, `InputWidget`, and `TextareaWidget` components
- Centralized style definitions with inheritance and extension
- Automatic style injection
- Browser-native ES module support
- Dynamic script loading with `Superiod.importScript()`
- Script lifecycle handling with `Superiod.afterScriptLoad()`
- Simple event management through `.on()` and `.off()`
- Lightweight API client utilities
- TypeScript declarations included
- No build step required

## Example

```html
<script type="module" src="./superiod/superiod.js"></script>
```

```js
// The style definition should come before the reference
Superiod.define( "primary-button", {
  base: {
    backgroundColor: "teal",
    color: "white",
    padding: "0.75rem 1rem",
  },
} );

const button = new ButtonWidget( {
  label: "Click me",
  style: "primary-button", // Make sure that there is a style definition with the specified key
} );

button.on( "click", () => {
  button.setLabel( "Clicked!" );
} );

document.querySelector( "#app" ).appendChild( button.render() );
```

## Dynamic Script Loading

```js
Superiod.importScript( "./sample.js" )
  .then( () => {
    console.log( "The script has finished loading." );
  } )
  .catch( ( error ) => {
    console.error( error );
} );
```

## After Script Has Loaded
Execute a code block only when a script with `data-superiod-module` and the module name specified (e.g: `data-superiod-module="simple-demo"`) has loaded.

```js
Superiod.afterScript( "simple-demo", () => { // get the state of the `simple-demo`
  // execute
} ).catch( err => console.log( "An error occured:", err ) );
```

Superiod is designed for developers who want reusable UI building blocks while keeping the simplicity and flexibility of standard browser APIs.