This repo contains the implementation of a simple compiler in Go
This repo is based on the code of Writing A Compiler In Go by Thorsten Ball

I have added some new features the toString builtin function, loops, comment, greater or equal equality, etc.

Small Monkey interpreter/VM in Go with extras: `while`/`for` loops, reassignment (`=`), `//` comments, arrays, hashes, functions/closures, and builtins (`len`, `first`, `last`, `rest`, `push`, `puts`, `toString`).

## Run

From the repo root:

```sh
GOCACHE=$(pwd)/.gocache go run .
```

That starts the REPL. Type Monkey code and hit enter.

## Quick demo

Paste this into the REPL to exercise most features:

```monkey
// simple demo of language features

let fib = fn(n) {if (n < 2) { n } else { fib(n - 1) + fib(n - 2) }};
fib(9); // Should return 34

let nums = [1, 2, 3];
let doubled = fn(xs) {let out = []; let i = 0; while (i < len(xs)) { out = push(out, xs[i] * 2); i = i + 1; } out; };

let triple = fn (values) {let output = []; let i = 0; while(i < len(values)) { output = push(output, values[i] * 3); i = i + 1; }; output;};

let numbers = [3, 5, 6, 7, 8, 9];
for (let i = 0; i < len(numbers); i = i + 1) {puts(numbers[i]);};

let table = {"name": "monkey", "nums": nums, "doubled": doubled(nums)};

puts("fib(6) =", fib(6));
puts("sum =", sum);
puts("table doubled =", table["doubled"]);
toString(sum); // returns "6"
```

Expected output (formatted by `puts`, final expression prints too):

```
fib(6) = 8
sum = 6
table doubled = [2, 4, 6]
"6"
```

Conditional
let allowedAge = 18;
let actualAge = 19;
if (actualAge >= allowedAge) {puts("You are old enough to do adult things");} else {puts("You're still a baby :)");}
