## Setup of properties or functions options

```javascript
var foo = new FooClass();
var mole = new Mole(foo);

// returns the given value
mole.setup(foo => foo.doSomething()).returns(1);
var result = foo.doSomething(); // Will return 1

// returns the given values by order of calls
mole.setup(foo => foo.doSomething()).returnsInOrder(1, 2, 'some value');
var result1 = foo.doSomething(); // Will return 1
var result2 = foo.doSomething(); // Will return 2
var result3 = foo.doSomething(); // Will return 'some value'
var result4 = foo.doSomething(); // Will return undefined

```