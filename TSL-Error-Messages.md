TSL is a wrapper system that piggybacks onto JavaScript. Sometimes errors in the code are detected by TSL, sometimes they are not. In such cases the actual reason for the error might not be obvious from the error message. This Wiki page is a collection of some error messages related and what they actually mean. 


## ReferenceError: `xxx` is not defined

... where `xxx` is a name of a TSL function. This error happens when a TSL function `xxx` is used, but is not defined.

**Example error message:**
```js
sub(a,b) // ReferenceError: sub is not defined
```

**Solutions:** 
Import the symbol from `nodes.js`:
```js
import { sub } from 'three/nodes';
```

Use chaining, if possible:
```js
a.sub(b)
```


## THREE.WebGLBackend: 'constructor' : too many arguments / Error while parsing WGSL: no matching constructor for 'func(...)'

where `func` is some user-defined function. This error may happen when a vector is passed instead of `float` (or `vec3` instead of `vec2`). 

**Example error message:**
```js
var v = vec3( 0, 0, 0 );
var rot = mat3( v, v, v, v, v, v, v, v, v );
```
In this use-case `mat3` expects 9 floats, but gets 9 `vec3` (or 27 `float`)

If possible run the shader in a WebGPU-enabled browser. WebGPU provides better error messages:

```
Error while parsing WGSL: :xx:xx error: no matching constructor for 'mat3x3<f32>(vec3<f32>, vec3<f32>, vec3<f32>, vec3<f32>, vec3<f32>, vec3<f32>, vec3<f32>, vec3<f32>, vec3<f32>)'
```



## Uncaught TypeError: Cannot read properties of null (reading 'build')

This error happens when a function is missing some of its parameters.

**Example error message:**
```js
var r = mix(v,u);
```
The missing third parameter of `mix` causes the error.

**Solutions:** 
```js
var r = mix(v,u,k);
```
