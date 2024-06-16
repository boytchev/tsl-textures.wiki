Learning TSL by guessing how things are done is tediously amazing and amazingly tedious activity. This Wiki contains small pieces of knowledge, that I have gathered while exploring TSL.

Disclaimer: This is a live projection of hypotheses based on experiments, some of the tidbits might be wrong or outdated.



<!------------------------>
***

# TSL functions

## Defining a function

The general template for a TSL function called *calculate* with parameters *a*, *b* and *c* is:

```js
const calculate = tslFn( ( [a,b,c] ) => {
   ...
} );
```

## Function layout

When a function is used before it is processed, TSL needs its description.  For example, a function called *calculate* with parameters 3d vectors *a* and *b* and float *c* , that returns a 2D vector is describes like this:

```js
calculate.setLayout( {
   name: 'calculate',
   type: 'vec2',
   inputs: [
      { name: 'a', type: 'vec3' },
      { name: 'b', type: 'vec3' },
      { name: 'c', type: 'float' },
   ]
} );
```

## Function names

Avoid giving names of custom functions that are the same as the reserved words and keywords in both WebGL2 and WebGPU shading languages. For example, do not name custom functions like *fn* or *name*.

```js
// do not do this
const fn = tslFn( ( [a,b] ) => {
   ...
} );

// do not do this
const main = tslFn( ( [a,b] ) => {
   ...
} );
```

<!------------------------>

***
# Math calculations

## Where is `mod`

There is no `mod` function. It can be implemented by user-defined function:

```js
const mod = tslFn( ([ x, y ]) => {
   return sub( x, floor( div( x, y ) ).mul( y ) );
} );
```

## Math as functions and as methods

Math can be used as functions, like this:

```js
mul(a,b)
```
But they can also be used as methods:

```js
a.mul(b)
```


<!------------------------>
***
# TSL variables

## `.toVar()` and `.assign()`

A complex expression in TSL is like a *tree* that is evaluated whenever it is used. For example, this code:

```js
k = pow(abs(mul(a,10)),5);
v = vec2(sin(k),cos(k));
```

is processed as if *k* is a macros, like this:

```js
v = vec2(sin(pow(abs(mul(a,10)),5)),cos(pow(abs(mul(a,10)),5)));
```

As a result, the value of *k* is calculated twice. To reduce the calculation, `.toVar()` creates a GPU variable for *k*, that stores it value. In the next example *k* is a GPU variable, and its calculated-and-stored value is reused for *v*:

```js
k = pow(abs(mul(a,10)),5).toVar();
v = vec2(sin(k),cos(k));
```

However, once a JavaScript variable is declared a TSL variable, its value must be changed via `.assign`:

```js
k = mul(a,10).toVar();
k.assign(pow(abs(k),5));
v = vec2(sin(k),cos(k));
```

Another reason to use `.assign()` is when an element of a variable will be modified:

```js
k = vec2(a,b).toVar();
k.x = exp(c);
```
