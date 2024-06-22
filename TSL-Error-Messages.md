TSL is a wrapper system that piggybacks onto JavaScript. Sometimes errors in the code are detected by TSL, sometimes they are not. In such cases the actual reason for the error might not be obvious from the error message. This Wiki page is a collection of some error messages related and what they actually mean. 

* [ReferenceError: xxx is not defined](https://github.com/boytchev/tsl-textures/wiki/_new#referenceerror-xxx-is-not-defined)

## ReferenceError: `xxx` is not defined

... where `xxx` is a name of a TSL function. This error happens when a TSL function `xxx` is used, but is not defined.

#### Example error message:
```js
sub(a,b) // ReferenceError: sub is not defined
```

#### Solutions 
Import the symbol from `nodes.js`:
```js
import { sub } from 'three/nodes';
```

Use chaining, if possible:
```js
a.sub(b)
```
