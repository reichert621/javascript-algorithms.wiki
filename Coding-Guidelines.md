
## Readability

### Favor declarative over imperative

Let's say we want to calculate the sum of the squares of all the odd integers in an array. We might write something like this:
```javascript
const calculate = (arr) => {
  let sum = 0;

  for (let i = 0; i < arr.length; i++) {
    let num = arr[i];

    // check if the number is odd
    if (num % 2 === 1) {
      // calculate the square of the number
      let squared = num * num;

      // add the squared value to the sum
      sum = sum + squared;
    }
  }

  return sum;
};
```
If we wanted to write it more declaratively, it might look something like this:
```javascript
const isOdd = (x) => x % 2 === 1;
const squared = (x) => x * x;
const sum = (x, y) => x + y;

const calculate = (arr) => {
  return arr
    .filter(isOdd)
    .map(squared)
    .reduce(sum);
};
```
Then, if we wanted to write another function that gets the sum of all the even integers in an array, it's very straightforward:
```javascript
const isEven = (x) => x % 2 === 0;
// or, using another function:
// const isEven = (x) => !isOdd(x)

const f = (arr) => {
  return arr
    .filter(isEven)
    .reduce(sum);
};
```

### Avoiding callback hell

It's very easy to find ourselves writing code that looks like this:
```javascript
function fetch(data, cb) {
  getSomeStuff(data, (err, stuff) => {
    if (err) return cb(err);

    getMoreStuff(data, (err, more) => {
      if (err) return cb(err);

      combineStuff(stuff, more, (err, combined) => {
        if (err) return cb(err);

        formatStuff(combined, (err, formatted) => {
          if (err) return cb(err);

          return cb(null, formatted);
        });
      });
    });
  });
}
```
There are a few problems here. First of all, it's aesthetically unappealing. Second, it's not very DRY, given how often we have to write `if (err) return cb(err)`. Lastly, it's a very inefficient way to manage the flow of our application.

One solution is to use promises, like so:
```javascript
function fetch(data, cb) {
  Promise.all([
      getSomeStuff(data),
      getMoreStuff(data)
    ])
    .then(result => combineStuff(...result))
    .then(combined => formatStuff(combined))
    .then(formatted => cb(null, formatted))
    .catch(err => cb(err));
}
```
Not only do promises read more nicely, but they allow us to run functions concurrently more effectively (as we do above with `getSomeStuff` and `getMoreStuff`), as well as simplify error handling.

Alternatively, another powerful solution to callback hell is pairing generator functions with a library like `co`, which roughly mimics the behavior of ES7's upcoming `async...await` feature.


## Simplicity

### Favor pure/stateless over side-effects/stateful functions

Consider:
```javascript
const setTotal = (order) => {
  order.total = sum(order.prices);
};

const setExpiration = (order) => {
  order.expiry = new Date(order.lastDay);
};

const format = () => {
  let order = {
    prices: [1, 2, 3],
    lastDay: '2020-01-01'
  };

  setTotal(order);
  setExpiration(order);

  return order;
};
```
Versus:
```javascript
const getTotal = (order) => {
  return sum(order.prices);
};

const getExpiration = (order) => {
  return new Date(order.lastDay);
};

const format = () => {
  let order = {
    prices: [1, 2, 3],
    lastDay: '2020-01-01'
  };

  return Object.assign(order, {
    total: getTotal(order),
    expiry: getExpiration(order)
  });
};
```

### Modularity

Modularity makes for much more composable and maintainable code.

### DRY code

DRY stands for "Don't Repeat Yourself", and is one of the principles that encourages modularity and refactoring.

### Refactoring 

Always be refactoring. Aim to remove as much code as possible. Test coverage is essential if we want to be able to refactor freely.


## Testing

### API testing

(Examples)

### Karma testing

(Examples)

### End-to-end testing

(Examples)

## Code Reviews

### Why they are important

(Explain)

### Etiquette 

(Examples)

### Guidelines

(Examples)



## Adding UI components

### Module

(Examples)

### Controller

(Examples)

### Factory/Service

(Examples)

### Component

(Examples)

### Template

(Examples)


## Writing APIs in Loopback

### Generating new models

(Examples)

### Writing remote methods

(Examples)

### Writing helper functions

(Examples)
