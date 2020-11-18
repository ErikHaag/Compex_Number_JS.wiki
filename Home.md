 Welcome to the Compex_Number_JS wiki!


***
## Creating a complex number
to create complex number a+b*i, simply call the function 
let z = createComplexVal(a,b);
it returns an object.

calling sub functions on z in this example allows us to modify z in various ways
please note that all these functions will overwrite z;

1. calling `z.add(<addend>);` will add the components of `z` and `<addend>`, both need to be complex number objects.
2. `z.multiply(<factor>);` is the same deal as adding, just multiplying instead of adding.
3. `z.scale(<factor>);` is like `z.multiply(<factor>);` but for just real numbers.
4. `z.power(<exponent>);` raises `z` to the `<exponent>` power, `<exponent>` has to be real.
5. `z.conjugate();` turns `z` into it's complex conjugate.
6. `z.setValue(<Real>,<Imag>);` allows you to set `z` to what ever you please. great with `z.getValue();`
7. `z.getValue();` doesn't overwrite `z`, but returns an object with the current real and imaginary components
`{
   x:this.r,
   y:this.i
}`