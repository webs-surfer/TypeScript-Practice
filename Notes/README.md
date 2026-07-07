# TypeScript Basics

**TypeScript = JavaScript + Static Typing**

## Advantages

- Detect errors during development
- Better IntelliSense
- Easier refactoring
- More readable code
- Better maintainability

## Compile & Run

```bash
# Compile TypeScript
tsc filename.ts

# Run compiled JavaScript
node filename.js
```

---

## Variables

```typescript
let username: string = "Rohan";
const age: number = 20;
let isLoggedIn: boolean = true;

console.log(username);
console.log(age);
console.log(isLoggedIn);
```

### Type Inference

TypeScript automatically detects the datatype.

```typescript
let city = "Delhi"; // string
let marks = 95; // number
let online = false; // boolean

console.log(typeof city);
console.log(typeof marks);
console.log(typeof online);
```

---

## Primitive Types

```typescript
// String
let firstName: string = "Rohan";
console.log(firstName);

// Number
let score: number = 98.5;
console.log(score);

// Boolean
let passed: boolean = true;
console.log(passed);

// Null
let value: null = null;
console.log(value);

// Undefined
let data: undefined = undefined;
console.log(data);

// BigInt
let bigNumber: bigint = 123456789123456789123456789n;
console.log(bigNumber);

// Symbol
let uniqueId: symbol = Symbol("id");
console.log(uniqueId);
```

---

## `any`

`any` disables type checking. Avoid using it whenever possible.

```typescript
let anything: any = "Hello";
console.log(anything);

anything = 100;
console.log(anything);

anything = true;
console.log(anything);
```

---

## `unknown`

Safer version of `any`. Cannot use the value until checking its type.

```typescript
let input: unknown = "Rohan";

// console.log(input.toUpperCase()) ❌ Error

if (typeof input === "string") {
    console.log(input.toUpperCase());
}
```

---

## `void`

Used mainly for functions that return nothing.

```typescript
function greet(): void {
    console.log("Welcome to TypeScript");
}

greet();
```

---

## `never`

Function never returns anything. Used for:

1. Infinite loops
2. Throwing errors

```typescript
function throwError(message: string): never {
    throw new Error(message);
}

// throwError("Something went wrong");
```

---

## Type Inference

No need to specify datatype every time.

```typescript
let language = "TypeScript";
let version = 5.0;
let learning = true;

console.log(language);
console.log(version);
console.log(learning);
```

---

## Type Annotation

Explicitly telling TypeScript the datatype.

```typescript
let company: string = "Microsoft";
let employees: number = 100000;
let listed: boolean = true;

console.log(company);
console.log(employees);
console.log(listed);
```

---

## Multiple Variable Declaration

```typescript
let studentName: string = "Rohan",
    studentAge: number = 20,
    graduated: boolean = false;

console.log(studentName);
console.log(studentAge);
console.log(graduated);
```

---

## Constants

```typescript
const PI: number = 3.14159;
console.log(PI);

// PI = 10; ❌ Error — Cannot assign because it is constant.
```

---

## Type Errors

```typescript
let country: string = "India";

// country = 20; ❌ Error

country = "Japan";
console.log(country);
```

---

## Summary

**Primitive Types**
`string` `number` `boolean` `null` `undefined` `bigint` `symbol`

**Special Types**
`any` `unknown` `void` `never`

TypeScript can:
- ✔ Infer Types
- ✔ Check Types
- ✔ Prevent Runtime Errors
- ✔ Improve Code Quality

---

# Arrays, Tuples & Objects

## Arrays

Array = Collection of values of the same datatype.

```typescript
// Method 1
let numbers: number[] = [10, 20, 30, 40];
console.log(numbers);

// Method 2
let fruits: Array<string> = ["Apple", "Banana", "Mango"];
console.log(fruits);
```

### Access Elements

```typescript
console.log(numbers[0]);
console.log(fruits[2]);
```

### Add / Remove Elements

```typescript
// Add Elements
numbers.push(50);
console.log(numbers);

// Remove Last Element
numbers.pop();
console.log(numbers);

// Remove First Element
numbers.shift();
console.log(numbers);

// Add at Beginning
numbers.unshift(100);
console.log(numbers);
```

### Length & Iteration

```typescript
console.log(numbers.length);

numbers.forEach((num) => {
    console.log(num);
});
```

### Array Methods

```typescript
let values: number[] = [2, 4, 6, 8, 10];

console.log(values.includes(6));
console.log(values.indexOf(8));

// Map
const doubled = values.map((num) => num * 2);
console.log(doubled);

// Filter
const even = values.filter((num) => num > 5);
console.log(even);

// Reduce
const total = values.reduce((acc, curr) => acc + curr, 0);
console.log(total);
```

### Readonly Arrays

Cannot modify the array.

```typescript
const colors: readonly string[] = ["Red", "Green", "Blue"];
console.log(colors);

// colors.push("Yellow"); ❌ Error
// colors.pop(); ❌ Error

// Readonly using Readonly<>
const cities: Readonly<string[]> = ["Delhi", "Mumbai", "Jaipur"];
console.log(cities);
```

### Multi-Dimensional Array

```typescript
const matrix: number[][] = [
    [1, 2],
    [3, 4],
    [5, 6]
];

console.log(matrix);
console.log(matrix[1][1]);
```

### Mixed Array (Union Types)

```typescript
const mixed: (string | number | boolean)[] = ["Rohan", 20, true];
console.log(mixed);
```

---

## Tuples

Tuple = Fixed number of elements with fixed datatype.

```typescript
let student: [string, number] = ["Rohan", 20];
console.log(student);
console.log(student[0]);
console.log(student[1]);

// Tuple Example
let employee: [number, string, boolean] = [101, "Rohan", true];
console.log(employee);

// Named Tuple (TS 4+)
let person: [name: string, age: number] = ["Rahul", 25];
console.log(person);

// Readonly Tuple
const coordinates: readonly [number, number] = [20, 40];
console.log(coordinates);
// coordinates[0] = 10; ❌ Error
```

---

## Objects

```typescript
const user = {
    name: "Rohan",
    age: 20,
    isLoggedIn: true
};

console.log(user);
```

### Object Type Annotation

```typescript
const student1: {
    name: string;
    age: number;
    city: string;
} = {
    name: "Rohan",
    age: 20,
    city: "Delhi"
};

console.log(student1);
console.log(student1.name);
console.log(student1.city);

// Update Values
student1.city = "Jaipur";
console.log(student1);
```

### Optional Properties

```typescript
const customer: {
    name: string;
    age?: number;
} = {
    name: "Amit"
};

console.log(customer);
```

### Readonly Properties

```typescript
const company1: {
    readonly id: number;
    name: string;
} = {
    id: 1,
    name: "Microsoft"
};

console.log(company1);
// company1.id = 10; ❌ Error
```

### Nested Objects

```typescript
const employeeInfo = {
    name: "Rohan",
    address: {
        city: "Delhi",
        pincode: 110001
    }
};

console.log(employeeInfo.address.city);
```

### Array of Objects

```typescript
const users = [
    { id: 1, name: "Rohan" },
    { id: 2, name: "Rahul" },
    { id: 3, name: "Aman" }
];

console.log(users);

users.forEach((user) => {
    console.log(user.name);
});
```

### Object Destructuring

```typescript
const car = {
    brand: "BMW",
    model: "X5",
    year: 2024
};

const { brand, model } = car;

console.log(brand);
console.log(model);
```

### Spread Operator

```typescript
const obj1 = { name: "Rohan" };
const obj2 = { age: 20 };
const obj3 = { ...obj1, ...obj2 };

console.log(obj3);
```

---

## Summary

**Arrays**
✔ `number[]` · ✔ `string[]` · ✔ `Array<Type>` · ✔ Readonly Arrays · ✔ Multi-dimensional Arrays

**Tuples**
✔ Fixed Length · ✔ Fixed Datatypes · ✔ Readonly Tuple · ✔ Named Tuple

**Objects**
✔ Type Annotation · ✔ Optional Properties · ✔ Readonly Properties · ✔ Nested Objects · ✔ Array of Objects · ✔ Destructuring · ✔ Spread Operator

---

# Functions

Functions in TypeScript are similar to JavaScript, but we can specify:

- ✔ Parameter Types
- ✔ Return Types
- ✔ Optional Parameters
- ✔ Default Parameters
- ✔ Rest Parameters
- ✔ Function Types
- ✔ Callbacks
- ✔ Function Overloading

## Basic Function

```typescript
function greet(name: string): string {
    return `Hello ${name}`;
}

console.log(greet("Rohan"));
```

## Function Without Return Value

`void` = Function returns nothing.

```typescript
function welcome(): void {
    console.log("Welcome to TypeScript");
}

welcome();
```

## Type Inference (Return Type)

```typescript
function add(num1: number, num2: number) {
    return num1 + num2;
}

console.log(add(10, 20));
```

## Explicit Return Type

```typescript
function multiply(num1: number, num2: number): number {
    return num1 * num2;
}

console.log(multiply(5, 6));
```

## Optional Parameters

Use `?` after parameter.

```typescript
function user(name: string, age?: number): void {
    console.log(name);
    console.log(age);
}

user("Rohan");
user("Rahul", 21);
```

## Default Parameters

```typescript
function country(name: string = "India"): void {
    console.log(name);
}

country();
country("Japan");
```

## Rest Parameters

Accept multiple values.

```typescript
function total(...numbers: number[]): number {
    return numbers.reduce((acc, curr) => acc + curr, 0);
}

console.log(total(10, 20, 30));
console.log(total(10, 20, 30, 40, 50));
```

## Mix of Normal + Rest Parameters

```typescript
function employee(name: string, ...skills: string[]) {
    console.log(name);
    console.log(skills);
}

employee("Rohan", "HTML", "CSS", "TS");
```

## Anonymous Function

```typescript
const hello = function (): void {
    console.log("Hello");
};

hello();
```

## Arrow Function

```typescript
const square = (num: number): number => {
    return num * num;
};

console.log(square(5));
```

## Implicit Return

```typescript
const cube = (num: number): number => num * num * num;

console.log(cube(4));
```

## Arrow Function Returning Object

```typescript
const person = () => ({
    name: "Rohan",
    age: 20
});

console.log(person());
```

## Function Type

```typescript
let addition: (a: number, b: number) => number;

addition = function (a, b) {
    return a + b;
};

console.log(addition(100, 200));
```

## Type Alias for Function

```typescript
type Calculate = (x: number, y: number) => number;

const subtract: Calculate = (x, y) => {
    return x - y;
};

console.log(subtract(50, 20));
```

## Callback Function

```typescript
function process(callback: () => void) {
    console.log("Processing...");
    callback();
}

process(() => {
    console.log("Completed");
});
```

## Function as Parameter

```typescript
function calculate(
    num1: number,
    num2: number,
    operation: (a: number, b: number) => number
) {
    return operation(num1, num2);
}

const answer = calculate(20, 10, (a, b) => a + b);
console.log(answer);
```

## Function Returning Function

```typescript
function message(name: string) {
    return function () {
        console.log(`Hello ${name}`);
    };
}

const greetUser = message("Rohan");
greetUser();
```

## Overloading

Same function name, different parameter types.

```typescript
function combine(a: number, b: number): number;
function combine(a: string, b: string): string;

function combine(a: any, b: any) {
    return a + b;
}

console.log(combine(10, 20));
console.log(combine("Hello ", "TypeScript"));
```

## `never` Return Type

Function never finishes normally.

```typescript
function throwError(message: string): never {
    throw new Error(message);
}

// throwError("Invalid Input");
```

## `this` in Functions

```typescript
const student = {
    name: "Rohan",
    greet() {
        console.log(`Welcome ${this.name}`);
    }
};

student.greet();
```

## Function With Object Parameter

```typescript
function createUser(user: { name: string; age: number }) {
    console.log(user.name);
    console.log(user.age);
}

createUser({ name: "Rohan", age: 20 });
```

## Function With Array Parameter

```typescript
function printNumbers(numbers: number[]) {
    numbers.forEach((num) => {
        console.log(num);
    });
}

printNumbers([10, 20, 30, 40]);
```

## Summary

✔ Function Parameters · ✔ Return Types · ✔ Type Inference · ✔ Optional Parameters · ✔ Default Parameters · ✔ Rest Parameters · ✔ Arrow Functions · ✔ Anonymous Functions · ✔ Callback Functions · ✔ Function Types · ✔ Type Alias for Functions · ✔ Function Returning Function · ✔ Function Overloading · ✔ `never` · ✔ Object Parameters · ✔ Array Parameters

---

# Type Aliases & Interfaces

Used to define the shape of data.

**Type Alias** — Creates a custom datatype. Can be used with primitives, objects, unions, tuples, functions, etc.

**Interface** — Mainly used for object structures. Can be extended. Can be merged.

## Type Alias

```typescript
type Name = string;
let firstName: Name = "Rohan";
console.log(firstName);
```

### For Number

```typescript
type Age = number;
const age: Age = 20;
console.log(age);
```

### For Object

```typescript
type User = {
    name: string;
    age: number;
    isLoggedIn: boolean;
};

const user: User = {
    name: "Rohan",
    age: 20,
    isLoggedIn: true
};

console.log(user);
```

### Optional Properties

```typescript
type Student = {
    name: string;
    age?: number;
};

const student1: Student = { name: "Rahul" };
console.log(student1);
```

### Readonly Properties

```typescript
type Employee = {
    readonly id: number;
    name: string;
};

const employee: Employee = { id: 101, name: "Rohan" };
console.log(employee);
// employee.id = 102; ❌ Error
```

### Nested Objects

```typescript
type Address = {
    city: string;
    state: string;
};

type Customer = {
    name: string;
    address: Address;
};

const customer: Customer = {
    name: "Amit",
    address: { city: "Delhi", state: "Delhi" }
};

console.log(customer);
```

### For Array

```typescript
type Numbers = number[];
const nums: Numbers = [10, 20, 30, 40];
console.log(nums);
```

### For Tuple

```typescript
type Person = [string, number];
const person: Person = ["Rohan", 20];
console.log(person);
```

### For Function

```typescript
type Add = (a: number, b: number) => number;
const add: Add = (a, b) => a + b;
console.log(add(10, 20));
```

## Interface

```typescript
interface UserInfo {
    name: string;
    age: number;
}

const userInfo: UserInfo = { name: "Rohan", age: 20 };
console.log(userInfo);
```

### Optional Property

```typescript
interface Car {
    brand: string;
    model?: string;
}

const car: Car = { brand: "BMW" };
console.log(car);
```

### Readonly Property

```typescript
interface Product {
    readonly id: number;
    name: string;
}

const laptop: Product = { id: 1, name: "MacBook" };
console.log(laptop);
// laptop.id = 2 ❌
```

### Method Inside Interface

```typescript
interface Animal {
    name: string;
    sound(): void;
}

const dog: Animal = {
    name: "Dog",
    sound() {
        console.log("Bark");
    }
};

dog.sound();
```

### Interface Extension

```typescript
interface PersonInfo {
    name: string;
}

interface EmployeeInfo extends PersonInfo {
    salary: number;
}

const emp: EmployeeInfo = { name: "Rohan", salary: 50000 };
console.log(emp);
```

### Multiple Interface Extension

```typescript
interface A {
    a: string;
}

interface B {
    b: number;
}

interface C extends A, B {
    c: boolean;
}

const obj: C = { a: "Hello", b: 20, c: true };
console.log(obj);
```

### Declaration Merging

Interfaces with the same name merge automatically.

```typescript
interface Teacher {
    name: string;
}

interface Teacher {
    subject: string;
}

const teacher: Teacher = { name: "Rohan", subject: "TypeScript" };
console.log(teacher);
```

### Index Signature

Allows dynamic property names.

```typescript
interface Dictionary {
    [key: string]: string;
}

const languages: Dictionary = { js: "JavaScript", ts: "TypeScript", py: "Python" };
console.log(languages);
```

### Function Interface

```typescript
interface Multiply {
    (a: number, b: number): number;
}

const multiply: Multiply = (a, b) => {
    return a * b;
};

console.log(multiply(5, 6));
```

### Array Interface

```typescript
interface StringArray {
    [index: number]: string;
}

const colors: StringArray = ["Red", "Green", "Blue"];
console.log(colors);
```

### Class Implementing Interface

```typescript
interface Shape {
    area(): number;
}

class Square implements Shape {
    constructor(private side: number) {}

    area(): number {
        return this.side * this.side;
    }
}

const square = new Square(5);
console.log(square.area());
```

### Intersection Type

```typescript
type Admin = { name: string };
type Permission = { role: string };

type AdminUser = Admin & Permission;

const admin: AdminUser = { name: "Rohan", role: "Developer" };
console.log(admin);
```

## Interface vs Type

| Type | Interface |
|---|---|
| ✔ Primitives | ✔ Objects |
| ✔ Objects | ✔ Classes |
| ✔ Arrays | ✔ Extending Interfaces |
| ✔ Tuples | ✔ Declaration Merging |
| ✔ Unions | |
| ✔ Intersections | |
| ✔ Functions | |

### When to Use?

- **Use Interface** → Objects, Classes, APIs
- **Use Type** → Union Types, Tuples, Functions, Advanced Types

## Summary

✔ Type Alias · ✔ Object Types · ✔ Arrays · ✔ Tuples · ✔ Function Types · ✔ Optional Properties · ✔ Readonly Properties · ✔ Nested Objects · ✔ Interfaces · ✔ Methods · ✔ Interface Extension · ✔ Declaration Merging · ✔ Index Signatures · ✔ Function Interfaces · ✔ Array Interfaces · ✔ Classes implementing Interfaces · ✔ Intersection Types

---

# Union Types, Literal Types, Type Guards & Type Assertions

Topics covered: Union Types · Literal Types · Intersection Types · Type Narrowing · `typeof` · `instanceof` · `in` Operator · Custom Type Guards · Type Assertions · Non-null Assertion · `as const`

## Union Types

A variable can store more than one datatype.

```typescript
let id: string | number;

id = 101;
console.log(id);

id = "EMP101";
console.log(id);
```

### In Functions

```typescript
function printId(id: number | string): void {
    console.log(id);
}

printId(100);
printId("A101");
```

## Type Narrowing

Before using a union type, narrow it.

```typescript
function display(value: string | number) {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else {
        console.log(value.toFixed(2));
    }
}

display("typescript");
display(45.678);
```

## Union Array

```typescript
const mixed: (string | number)[] = ["Rohan", 20, "Delhi", 95];
console.log(mixed);
```

## Literal Types

Variable can contain only specific values.

```typescript
let direction: "left" | "right" | "up" | "down";

direction = "left";
direction = "up";
// direction = "forward"; ❌ Error

console.log(direction);
```

### Boolean Literal

```typescript
let status: true;
status = true;
// status = false; ❌ Error
console.log(status);
```

### String Literal

```typescript
type Theme = "light" | "dark";
let theme: Theme = "dark";
console.log(theme);
```

### Number Literal

```typescript
type Dice = 1 | 2 | 3 | 4 | 5 | 6;
let dice: Dice = 5;
console.log(dice);
```

## Intersection Types

Combine multiple types.

```typescript
type Person = { name: string };
type Employee = { salary: number };

type Staff = Person & Employee;

const emp: Staff = { name: "Rohan", salary: 50000 };
console.log(emp);
```

## `typeof` Type Guard

```typescript
function print(value: string | number) {
    if (typeof value === "string") {
        console.log(value.length);
    } else {
        console.log(value * 10);
    }
}

print("Hello");
print(20);
```

## `instanceof` Type Guard

```typescript
class Dog {
    bark() {
        console.log("Bark");
    }
}

class Cat {
    meow() {
        console.log("Meow");
    }
}

function animalSound(animal: Dog | Cat) {
    if (animal instanceof Dog) {
        animal.bark();
    } else {
        animal.meow();
    }
}

animalSound(new Dog());
animalSound(new Cat());
```

## `in` Operator

Checks whether a property exists.

```typescript
type Fish = { swim(): void };
type Bird = { fly(): void };

function move(animal: Fish | Bird) {
    if ("swim" in animal) {
        animal.swim();
    } else {
        animal.fly();
    }
}

move({ swim() { console.log("Swimming"); } });
move({ fly() { console.log("Flying"); } });
```

## Custom Type Guard

```typescript
type Student = { roll: number };
type Teacher = { subject: string };

function isStudent(person: Student | Teacher): person is Student {
    return (person as Student).roll !== undefined;
}

const person1: Student = { roll: 12 };

if (isStudent(person1)) {
    console.log(person1.roll);
}
```

## Type Assertion

Tell TypeScript the datatype manually.

```typescript
let value: unknown = "TypeScript";
let length = (value as string).length;
console.log(length);

// Alternative Syntax
let language = <string>value;
console.log(language);
```

## Non-null Assertion

`!` tells TypeScript that value is not null.

```typescript
let username: string | null = "Rohan";
console.log(username!.toUpperCase());
```

## `as const`

Makes values readonly and literal.

```typescript
const colors = ["Red", "Green", "Blue"] as const;
console.log(colors);
// colors.push("Black"); ❌ Error

// Object Example
const user = { name: "Rohan", age: 20 } as const;
console.log(user);
// user.name = "Rahul"; ❌ Error
```

## Discriminated Union

A common property is used to identify types.

```typescript
type Circle = { kind: "circle"; radius: number };
type Rectangle = { kind: "rectangle"; width: number; height: number };

type Shape = Circle | Rectangle;

function area(shape: Shape) {
    if (shape.kind === "circle") {
        return Math.PI * shape.radius ** 2;
    }
    return shape.width * shape.height;
}

console.log(area({ kind: "circle", radius: 5 }));
console.log(area({ kind: "rectangle", width: 10, height: 20 }));
```

## Exhaustiveness Check

```typescript
function check(value: never): never {
    throw new Error("Unexpected Value");
}
```

## Summary

✔ Union Types · ✔ Union Arrays · ✔ Literal Types · ✔ String Literals · ✔ Number Literals · ✔ Boolean Literals · ✔ Intersection Types · ✔ Type Narrowing · ✔ `typeof` · ✔ `instanceof` · ✔ `in` Operator · ✔ Custom Type Guards · ✔ Type Assertion · ✔ Non-null Assertion · ✔ `as const` · ✔ Discriminated Unions · ✔ Exhaustiveness Checking

---

# Enums

An Enum is a special TypeScript feature used to define a set of named constants.

**Advantages**
✔ Improves readability · ✔ Prevents invalid values · ✔ Easy to maintain · ✔ Used for status, roles, directions, etc.

## Numeric Enum

By default, enums start from 0.

```typescript
enum Direction {
    Up,
    Down,
    Left,
    Right
}

console.log(Direction.Up);    // 0
console.log(Direction.Down);  // 1
console.log(Direction.Left);  // 2
console.log(Direction.Right); // 3
```

## Custom Starting Value

```typescript
enum Status {
    Pending = 1,
    Approved,
    Rejected
}

console.log(Status.Pending);  // 1
console.log(Status.Approved); // 2
console.log(Status.Rejected); // 3
```

## Custom Values

```typescript
enum HTTPStatus {
    Success = 200,
    NotFound = 404,
    ServerError = 500
}

console.log(HTTPStatus.Success);
console.log(HTTPStatus.NotFound);
```

## String Enum

Every value must be assigned manually.

```typescript
enum Role {
    Admin = "ADMIN",
    User = "USER",
    Guest = "GUEST"
}

console.log(Role.Admin);
console.log(Role.User);
console.log(Role.Guest);
```

## Using Enums

```typescript
enum PaymentStatus {
    Pending,
    Paid,
    Failed
}

let payment = PaymentStatus.Paid;
console.log(payment);
```

## Enum as Function Parameter

```typescript
enum DirectionType {
    North,
    South,
    East,
    West
}

function move(direction: DirectionType) {
    console.log(direction);
}

move(DirectionType.North);
move(DirectionType.East);
```

## Enum as Return Type

```typescript
enum LoginStatus {
    Success,
    Failed
}

function login(): LoginStatus {
    return LoginStatus.Success;
}

console.log(login());
```

## Enum Inside Object

```typescript
enum UserRole {
    Admin,
    User
}

const employee = {
    name: "Rohan",
    role: UserRole.Admin
};

console.log(employee);
```

## Reverse Mapping

Works only with Numeric Enums.

```typescript
enum Color {
    Red,
    Green,
    Blue
}

console.log(Color.Red); // 0
console.log(Color[0]);  // Red
```

## Computed Enum Values

```typescript
enum Size {
    Small = 10,
    Medium = Small * 2,
    Large = Medium * 2
}

console.log(Size.Small);
console.log(Size.Medium);
console.log(Size.Large);
```

## Const Enum

Compiled away during compilation — produces better performance.

```typescript
const enum Months {
    January,
    February,
    March
}

let currentMonth = Months.March;
console.log(currentMonth);
```

## Heterogeneous Enum

Can contain both string and number values. Not recommended.

```typescript
enum Mixed {
    Yes = 1,
    No = "NO"
}

console.log(Mixed.Yes);
console.log(Mixed.No);
```

## Enum Type

```typescript
enum Theme {
    Light,
    Dark
}

let currentTheme: Theme = Theme.Dark;
console.log(currentTheme);
```

## Enum Comparison

```typescript
enum Permission {
    Read,
    Write,
    Delete
}

let access = Permission.Write;

if (access === Permission.Write) {
    console.log("Write Permission Granted");
}
```

## Iterating Enum

```typescript
enum Days {
    Monday,
    Tuesday,
    Wednesday
}

for (const key in Days) {
    console.log(key);
}

/*
Output:
0
1
2
Monday
Tuesday
Wednesday

Numeric enums generate reverse mapping.
*/
```

## `keyof typeof` Enum

Gets enum keys as a type.

```typescript
enum Fruit {
    Apple,
    Mango,
    Orange
}

type FruitKeys = keyof typeof Fruit;

let fruit: FruitKeys;

fruit = "Apple";
fruit = "Mango";
// fruit = "Banana"; ❌ Error

console.log(fruit);
```

## Real World Example

```typescript
enum OrderStatus {
    Pending,
    Processing,
    Shipped,
    Delivered,
    Cancelled
}

function trackOrder(status: OrderStatus) {
    switch (status) {
        case OrderStatus.Pending:
            console.log("Order Pending");
            break;
        case OrderStatus.Processing:
            console.log("Order Processing");
            break;
        case OrderStatus.Shipped:
            console.log("Order Shipped");
            break;
        case OrderStatus.Delivered:
            console.log("Order Delivered");
            break;
        case OrderStatus.Cancelled:
            console.log("Order Cancelled");
            break;
    }
}

trackOrder(OrderStatus.Shipped);
```

## When to Use Enums

Good use cases: ✔ User Roles · ✔ HTTP Status · ✔ Directions · ✔ Order Status · ✔ Payment Status · ✔ Theme · ✔ Game States

## Enum vs Union Types

| Enum | Union Type |
|---|---|
| ✔ Runtime Object | ✔ Lightweight |
| ✔ Named Constants | ✔ No JavaScript Output |
| ✔ Reverse Mapping | ✔ Preferred in Modern TypeScript |
| ✔ More Structured | ✔ Better with Literal Types |

```typescript
type Role = "Admin" | "User" | "Guest";
```

Modern TypeScript often prefers literal unions instead of enums.

## Summary

✔ Numeric Enum · ✔ String Enum · ✔ Custom Values · ✔ Enum Parameters · ✔ Enum Return Types · ✔ Reverse Mapping · ✔ Computed Values · ✔ Const Enum · ✔ Heterogeneous Enum · ✔ `keyof typeof` Enum · ✔ Enum Comparison · ✔ Enum Iteration · ✔ Real World Examples

---

# Classes & Object-Oriented Programming (Part 1)

A class is a blueprint for creating objects.

**OOP Pillars**
✔ Encapsulation · ✔ Inheritance · ✔ Polymorphism · ✔ Abstraction

## Creating a Class

```typescript
class Student {
    name: string = "Rohan";
    age: number = 20;
}

const student1 = new Student();

console.log(student1.name);
console.log(student1.age);
```

## Constructor

Constructor runs automatically when an object is created.

```typescript
class Employee {
    name: string;
    salary: number;

    constructor(name: string, salary: number) {
        this.name = name;
        this.salary = salary;
    }
}

const emp1 = new Employee("Rahul", 50000);
console.log(emp1);
```

## Class Methods

```typescript
class User {
    username: string;

    constructor(username: string) {
        this.username = username;
    }

    welcome(): void {
        console.log(`Welcome ${this.username}`);
    }
}

const user = new User("Rohan");
user.welcome();
```

## Multiple Methods

```typescript
class Calculator {
    add(a: number, b: number): number {
        return a + b;
    }

    subtract(a: number, b: number): number {
        return a - b;
    }

    multiply(a: number, b: number): number {
        return a * b;
    }
}

const calc = new Calculator();

console.log(calc.add(10, 20));
console.log(calc.subtract(20, 10));
console.log(calc.multiply(10, 5));
```

## `public` Access Modifier

Default modifier. Accessible everywhere.

```typescript
class Car {
    public brand: string;

    constructor(brand: string) {
        this.brand = brand;
    }
}

const car = new Car("BMW");
console.log(car.brand);
```

## `private` Access Modifier

Accessible only inside the class.

```typescript
class BankAccount {
    private balance: number;

    constructor(balance: number) {
        this.balance = balance;
    }

    showBalance() {
        console.log(this.balance);
    }
}

const account = new BankAccount(5000);
account.showBalance();
// console.log(account.balance); ❌ Error
```

## `protected` Access Modifier

Accessible inside the class and child classes.

```typescript
class Animal {
    protected name: string;

    constructor(name: string) {
        this.name = name;
    }
}

class Dog extends Animal {
    display() {
        console.log(this.name);
    }
}

const dog = new Dog("Tommy");
dog.display();
```

## Readonly Properties

Can be assigned only once.

```typescript
class Product {
    readonly id: number;

    constructor(id: number) {
        this.id = id;
    }
}

const laptop = new Product(101);
console.log(laptop.id);
// laptop.id = 200; ❌ Error
```

## Parameter Properties

Short syntax for declaring properties.

```typescript
class Person {
    constructor(
        public name: string,
        public age: number
    ) {}
}

const person = new Person("Rohan", 20);
console.log(person);
```

## Getters

Used to read values.

```typescript
class Circle {
    constructor(private radius: number) {}

    get area(): number {
        return Math.PI * this.radius * this.radius;
    }
}

const circle = new Circle(10);
console.log(circle.area);
```

## Setters

Used to update values.

```typescript
class EmployeeSalary {
    private salary: number = 0;

    set updateSalary(value: number) {
        this.salary = value;
    }

    get currentSalary() {
        return this.salary;
    }
}

const employee = new EmployeeSalary();
employee.updateSalary = 60000;
console.log(employee.currentSalary);
```

## Static Properties

Belong to class, not objects.

```typescript
class Company {
    static companyName = "Microsoft";
}

console.log(Company.companyName);
```

## Static Methods

```typescript
class Maths {
    static square(num: number) {
        return num * num;
    }
}

console.log(Maths.square(5));
```

## `this` Keyword

```typescript
class Mobile {
    constructor(public brand: string) {}

    showBrand() {
        console.log(this.brand);
    }
}

const phone = new Mobile("Samsung");
phone.showBrand();
```

## Objects From Class

```typescript
class Book {
    constructor(
        public title: string,
        public author: string
    ) {}
}

const book1 = new Book("Atomic Habits", "James Clear");
const book2 = new Book("Clean Code", "Robert C. Martin");

console.log(book1);
console.log(book2);
```

## Class Expression

```typescript
const StudentClass = class {
    constructor(public name: string) {}
};

const s1 = new StudentClass("Rohan");
console.log(s1);
```

## Summary

✔ Classes · ✔ Objects · ✔ Constructors · ✔ Methods · ✔ Public · ✔ Private · ✔ Protected · ✔ Readonly · ✔ Parameter Properties · ✔ Getters · ✔ Setters · ✔ Static Properties · ✔ Static Methods · ✔ `this` Keyword · ✔ Class Expressions

---

# Advanced Object-Oriented Programming (Part 7.2)

Topics covered: Inheritance · `extends` · `super()` · Method Overriding · Protected Members · Abstract Classes · Abstract Methods · Interfaces with Classes · Polymorphism · `instanceof` · Encapsulation · Singleton Pattern · Factory Pattern

## Inheritance

Inheritance allows one class to inherit properties and methods from another class.

Parent Class → Base Class
Child Class → Derived Class

### Basic Inheritance

```typescript
class Animal {
    name: string;

    constructor(name: string) {
        this.name = name;
    }

    speak() {
        console.log(`${this.name} makes a sound`);
    }
}

class Dog extends Animal {
    bark() {
        console.log(`${this.name} barks`);
    }
}

const dog1 = new Dog("Tommy");
dog1.speak();
dog1.bark();
```

### `super()` Keyword

`super()` calls the parent constructor.

```typescript
class Person {
    constructor(public name: string) {}
}

class Student extends Person {
    constructor(name: string, public roll: number) {
        super(name);
    }
}

const student = new Student("Rohan", 101);
console.log(student);
```

### Inheriting Methods

```typescript
class Vehicle {
    start() {
        console.log("Vehicle Started");
    }
}

class Bike extends Vehicle {}

const bike = new Bike();
bike.start();
```

### Method Overriding

Child class can provide its own implementation.

```typescript
class Shape {
    area() {
        console.log("Calculating area");
    }
}

class Rectangle extends Shape {
    area() {
        console.log("Rectangle Area");
    }
}

const rectangle = new Rectangle();
rectangle.area();
```

### `super` With Methods

```typescript
class Parent {
    show() {
        console.log("Parent Method");
    }
}

class Child extends Parent {
    show() {
        super.show();
        console.log("Child Method");
    }
}

const child = new Child();
child.show();
```

## Protected Members

Accessible inside class and child classes.

```typescript
class Employee {
    protected salary: number;

    constructor(salary: number) {
        this.salary = salary;
    }
}

class Manager extends Employee {
    displaySalary() {
        console.log(this.salary);
    }
}

const manager = new Manager(90000);
manager.displaySalary();
```

## Abstract Class

Abstract class cannot create objects — used as a blueprint.

```typescript
abstract class Database {
    abstract connect(): void;

    disconnect() {
        console.log("Database disconnected");
    }
}

// const db = new Database(); ❌ Error

class MySQL extends Database {
    connect() {
        console.log("Connected to MySQL");
    }
}

const mysql = new MySQL();
mysql.connect();
mysql.disconnect();
```

### Abstract Methods

Child class must implement abstract methods.

```typescript
abstract class Payment {
    abstract pay(amount: number): void;
}

class CreditCard extends Payment {
    pay(amount: number) {
        console.log(`Paid ${amount} using Credit Card`);
    }
}

const payment = new CreditCard();
payment.pay(500);
```

## Interfaces With Classes

```typescript
interface UserInterface {
    name: string;
    login(): void;
}

class Admin implements UserInterface {
    constructor(public name: string) {}

    login() {
        console.log(`${this.name} logged in`);
    }
}

const admin = new Admin("Rohan");
admin.login();
```

### Multiple Interfaces Implementation

```typescript
interface Camera {
    takePhoto(): void;
}

interface GPS {
    location(): void;
}

class Smartphone implements Camera, GPS {
    takePhoto() {
        console.log("Photo captured");
    }

    location() {
        console.log("Location detected");
    }
}

const phone = new Smartphone();
phone.takePhoto();
phone.location();
```

## Polymorphism

Same method name, different behavior.

```typescript
class AnimalBase {
    sound() {
        console.log("Animal Sound");
    }
}

class Cat extends AnimalBase {
    sound() {
        console.log("Meow");
    }
}

class Cow extends AnimalBase {
    sound() {
        console.log("Moo");
    }
}

const animals: AnimalBase[] = [new Cat(), new Cow()];

animals.forEach(animal => {
    animal.sound();
});
```

## `instanceof`

```typescript
class Car {
    drive() {
        console.log("Driving");
    }
}

const myCar = new Car();
console.log(myCar instanceof Car);
```

## Encapsulation

Binding data and methods together. Private variables protect data.

```typescript
class Bank {
    private balance: number;

    constructor(balance: number) {
        this.balance = balance;
    }

    deposit(amount: number) {
        this.balance += amount;
    }

    getBalance() {
        return this.balance;
    }
}

const bank = new Bank(1000);
bank.deposit(500);
console.log(bank.getBalance());
```

## Singleton Pattern

Only one object can be created.

```typescript
class Singleton {
    private static instance: Singleton;

    private constructor() {}

    static getInstance() {
        if (!Singleton.instance) {
            Singleton.instance = new Singleton();
        }
        return Singleton.instance;
    }
}

const obj1 = Singleton.getInstance();
const obj2 = Singleton.getInstance();

console.log(obj1 === obj2);
```

## Factory Pattern

Creates objects without exposing creation logic.

```typescript
interface VehicleInterface {
    drive(): void;
}

class CarFactory implements VehicleInterface {
    drive() {
        console.log("Car Driving");
    }
}

class BikeFactory implements VehicleInterface {
    drive() {
        console.log("Bike Driving");
    }
}

function createVehicle(type: string): VehicleInterface {
    if (type === "car") {
        return new CarFactory();
    }
    return new BikeFactory();
}

const vehicle = createVehicle("car");
vehicle.drive();
```

## Real World Example

```typescript
abstract class UserAccount {
    constructor(public username: string) {}

    abstract access(): void;
}

class NormalUser extends UserAccount {
    access() {
        console.log("Limited Access");
    }
}

class PremiumUser extends UserAccount {
    access() {
        console.log("Premium Access");
    }
}

const users: UserAccount[] = [
    new NormalUser("Amit"),
    new PremiumUser("Rohan")
];

users.forEach(user => {
    user.access();
});
```

## Summary

**Inheritance** — ✔ `extends` · ✔ `super()`

**Access Modifiers** — ✔ `public` · ✔ `private` · ✔ `protected`

**Advanced OOP** — ✔ Method Overriding · ✔ Abstract Classes · ✔ Abstract Methods · ✔ Interfaces · ✔ Multiple Interfaces · ✔ Polymorphism · ✔ `instanceof` · ✔ Encapsulation

**Design Patterns** — ✔ Singleton Pattern · ✔ Factory Pattern

---

# Generics

Generics allow us to create reusable components that work with different datatypes while maintaining type safety.

- **Without Generics:** we need to create separate functions for every datatype.
- **With Generics:** one function works with multiple datatypes.

**Syntax:**
```typescript
function functionName<T>(parameter: T): T
```
`T` = Type Parameter (placeholder)

## Basic Generic Function

```typescript
function identity<T>(value: T): T {
    return value;
}

console.log(identity<string>("TypeScript"));
console.log(identity<number>(100));
console.log(identity<boolean>(true));
```

### Type Inference With Generics

```typescript
console.log(identity("Rohan"));
console.log(identity(20));
```

## Generic Arrow Function

```typescript
const getValue = <T>(value: T): T => {
    return value;
};

console.log(getValue<string>("Hello"));
console.log(getValue<number>(500));
```

## Multiple Generic Types

```typescript
function pair<T, U>(first: T, second: U) {
    return { first, second };
}

const result = pair<string, number>("Age", 20);
console.log(result);
```

## Generic Array

```typescript
function getFirst<T>(arr: T[]): T {
    return arr[0];
}

console.log(getFirst<number>([10, 20, 30]));
console.log(getFirst<string>(["Apple", "Mango"]));
```

### With Type Inference

```typescript
const numbers = [1, 2, 3, 4];
console.log(getFirst(numbers));
```

## Generic Interface

```typescript
interface Box<T> {
    value: T;
}

const numberBox: Box<number> = { value: 100 };
const stringBox: Box<string> = { value: "Hello" };

console.log(numberBox);
console.log(stringBox);
```

## Generic Object

```typescript
interface User<T> {
    name: string;
    data: T;
}

const user1: User<number> = { name: "Rohan", data: 20 };
const user2: User<string> = { name: "Rahul", data: "Developer" };

console.log(user1);
console.log(user2);
```

## Generic Class

```typescript
class Storage<T> {
    private data: T[] = [];

    add(item: T) {
        this.data.push(item);
    }

    getItems(): T[] {
        return this.data;
    }
}

const numberStorage = new Storage<number>();
numberStorage.add(10);
numberStorage.add(20);
console.log(numberStorage.getItems());

const stringStorage = new Storage<string>();
stringStorage.add("HTML");
stringStorage.add("TypeScript");
console.log(stringStorage.getItems());
```

## Generic Constraints

Sometimes we need to restrict the datatype using `extends`.

```typescript
function getLength<T extends { length: number }>(value: T) {
    return value.length;
}

console.log(getLength("TypeScript"));
console.log(getLength([1, 2, 3, 4]));

// getLength(100); ❌ Error — number has no length property
```

## `keyof` With Generics

`keyof` gets all keys of an object.

```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K) {
    return obj[key];
}

const user = { name: "Rohan", age: 20, city: "Delhi" };

console.log(getProperty(user, "name"));
console.log(getProperty(user, "age"));
// getProperty(user, "salary"); ❌ Error
```

## Generic Functions With Default Types

```typescript
function createArray<T = string>(value: T): T[] {
    return [value];
}

console.log(createArray("Hello"));
console.log(createArray<number>(100));
```

## Generic Interface With Multiple Types

```typescript
interface ResponseData<T, U> {
    status: number;
    message: string;
    data: T;
    meta: U;
}

const response: ResponseData<string, number> = {
    status: 200,
    message: "Success",
    data: "User Created",
    meta: 1
};

console.log(response);
```

## Generic Callback

```typescript
function processData<T>(data: T, callback: (value: T) => void) {
    callback(data);
}

processData<string>("TypeScript", (value) => {
    console.log(value.toUpperCase());
});
```

## Generic Promise

```typescript
function fetchData(): Promise<string> {
    return new Promise((resolve) => {
        resolve("Data Loaded");
    });
}

fetchData().then(data => {
    console.log(data);
});
```

## Generic API Response Example

```typescript
interface ApiResponse<T> {
    success: boolean;
    data: T;
}

interface Product {
    id: number;
    name: string;
}

const productResponse: ApiResponse<Product> = {
    success: true,
    data: { id: 1, name: "Laptop" }
};

console.log(productResponse);
```

## Generic Stack Example

```typescript
class Stack<T> {
    private items: T[] = [];

    push(item: T) {
        this.items.push(item);
    }

    pop(): T | undefined {
        return this.items.pop();
    }
}

const stack = new Stack<number>();
stack.push(10);
stack.push(20);
console.log(stack.pop());
```

## Generic Type Alias

```typescript
type ApiResult<T> = {
    data: T;
    error: string | null;
};

const resultData: ApiResult<number> = { data: 100, error: null };
console.log(resultData);
```

## Generic Utility Function Example

```typescript
function reverse<T>(items: T[]): T[] {
    return items.reverse();
}

console.log(reverse<number>([1, 2, 3]));
console.log(reverse<string>(["A", "B", "C"]));
```

## When to Use Generics

Use generics when:

- ✔ Same logic works with different datatypes
- ✔ Need reusable components
- ✔ Need type safety
- ✔ Building libraries
- ✔ Working with APIs
- ✔ Creating utility functions

## Summary

✔ Generic Functions · ✔ Generic Arrow Functions · ✔ Generic Arrays · ✔ Generic Interfaces · ✔ Generic Classes · ✔ Multiple Generics · ✔ Generic Constraints · ✔ `keyof` with Generics · ✔ Default Generic Types · ✔ Generic Callbacks · ✔ Generic Promise · ✔ API Response Types · ✔ Generic Data Structures · ✔ Generic Type Aliases

---

# Advanced TypeScript Types (Part 1)

Topics covered: `keyof` · `typeof` · Indexed Access Types · Type Queries · Mapped Types · Conditional Types · Template Literal Types

## `keyof` Operator

`keyof` creates a union of all keys of an object type.

```typescript
type User = {
    name: string;
    age: number;
    city: string;
};

type UserKeys = keyof User;

let key: UserKeys;

key = "name";
key = "age";
key = "city";
// key = "email"; ❌ Error

console.log(key);
```

### `keyof` With Objects

```typescript
function getValue<T, K extends keyof T>(object: T, key: K) {
    return object[key];
}

const person = { name: "Rohan", age: 20, country: "India" };

console.log(getValue(person, "name"));
console.log(getValue(person, "age"));
```

## `typeof` Operator

`typeof` is used to create a type from an existing variable.

```typescript
const user = { name: "Rohan", age: 20, active: true };

type UserType = typeof user;

const newUser: UserType = { name: "Rahul", age: 25, active: false };
console.log(newUser);
```

### `typeof` With Arrays

```typescript
const languages = ["JavaScript", "TypeScript", "Python"];

type Language = typeof languages[number];

let lang: Language;
lang = "JavaScript";
// lang = "Java"; ❌ Error

console.log(lang);
```

## Indexed Access Types

Access a specific property type from another type.

```typescript
type Employee = {
    id: number;
    name: string;
    salary: number;
};

type EmployeeName = Employee["name"];

let employeeName: EmployeeName;
employeeName = "Rohan";
// employeeName = 100; ❌ Error

console.log(employeeName);
```

### Multiple Keys

```typescript
type EmployeeInfo = Employee["name" | "salary"];

let info: EmployeeInfo;
info = "Developer";
info = 50000;

console.log(info);
```

## Mapped Types

Create a new type by transforming existing types.

```typescript
// Syntax:
// { [Property in Keys]: Type }

type UserData = {
    name: string;
    age: number;
    email: string;
};

type OptionalUser = {
    [K in keyof UserData]?: UserData[K];
};

const userData: OptionalUser = { name: "Rohan" };
console.log(userData);
```

### Readonly Mapped Type

```typescript
type ReadonlyUser = {
    readonly [K in keyof UserData]: UserData[K];
};

const readonlyUser: ReadonlyUser = {
    name: "Rahul",
    age: 20,
    email: "test@gmail.com"
};

console.log(readonlyUser);
// readonlyUser.age = 30; ❌ Error
```

## Conditional Types

Works like if-else for types.

```typescript
// Syntax: Condition ? TrueType : FalseType

type IsString<T> = T extends string ? "YES" : "NO";

type A = IsString<string>; // "YES"
type B = IsString<number>; // "NO"
```

### Conditional Type Example

```typescript
type CheckArray<T> = T extends any[] ? "Array" : "Not Array";

type Result1 = CheckArray<string[]>; // "Array"
type Result2 = CheckArray<number>;   // "Not Array"
```

## `infer` Keyword

Used inside conditional types to infer a type.

```typescript
type ReturnValue<T> = T extends () => infer R ? R : never;

type FunctionResult = ReturnValue<() => string>; // string
```

## Template Literal Types

Creates string types using templates.

```typescript
type Color = "red" | "blue";
type Size = "small" | "large";

type ProductName = `${Color}-${Size}`;

let product: ProductName;

product = "red-small";
product = "blue-large";
// product = "green-small"; ❌ Error

console.log(product);
```

### Template Literal Example

```typescript
type Event = "click" | "hover" | "scroll";

type Handler = `on${Capitalize<Event>}`;

let eventHandler: Handler;

eventHandler = "onClick";
eventHandler = "onHover";
// eventHandler = "click"; ❌ Error
```

## Recursive Types

A type referring to itself.

```typescript
type TreeNode = {
    value: number;
    children?: TreeNode[];
};

const tree: TreeNode = {
    value: 1,
    children: [{ value: 2 }, { value: 3 }]
};

console.log(tree);
```

## Function Type Extraction

```typescript
function add(a: number, b: number) {
    return a + b;
}

type AddFunction = typeof add;

const operation: AddFunction = (a, b) => {
    return a + b;
};

console.log(operation(5, 10));
```

## Summary

- **`keyof`** — Get object keys as types
- **`typeof`** — Create type from variable
- **Indexed Access Types** — Access property types
- **Mapped Types** — Transform existing types
- **Conditional Types** — Type level if-else
- **`infer`** — Extract types
- **Template Literal Types** — Create dynamic string types
- **Recursive Types** — Self-referencing types

---

# TypeScript Utility Types (Part 9.2)

Utility Types are built-in TypeScript helpers that allow us to transform existing types into new types.

Common utility types: `Partial` · `Required` · `Readonly` · `Pick` · `Omit` · `Record` · `Exclude` · `Extract` · `NonNullable` · `ReturnType` · `Parameters` · `ConstructorParameters` · `Awaited`

## `Partial<T>`

Makes all properties optional.

```typescript
interface User {
    name: string;
    age: number;
    email: string;
}

const user1: User = { name: "Rohan", age: 20, email: "rohan@gmail.com" };

type PartialUser = Partial<User>;

const user2: PartialUser = { name: "Rahul" };
console.log(user2);
```

### Real World Example — Updating User Profile

```typescript
function updateUser(id: number, data: Partial<User>) {
    console.log(id);
    console.log(data);
}

updateUser(101, { name: "Amit" });
```

## `Required<T>`

Makes all optional properties required.

```typescript
interface Profile {
    name: string;
    age?: number;
    city?: string;
}

type RequiredProfile = Required<Profile>;

const profile: RequiredProfile = { name: "Rohan", age: 20, city: "Delhi" };
console.log(profile);
```

## `Readonly<T>`

Makes all properties readonly.

```typescript
interface Product {
    id: number;
    name: string;
}

type ReadonlyProduct = Readonly<Product>;

const product: ReadonlyProduct = { id: 1, name: "Laptop" };
console.log(product);
// product.name = "Mobile"; ❌ Error
```

## `Pick<T, K>`

Creates a new type by selecting specific properties.

```typescript
interface Employee {
    id: number;
    name: string;
    salary: number;
    department: string;
}

type EmployeeBasic = Pick<Employee, "name" | "department">;

const employee: EmployeeBasic = { name: "Rohan", department: "IT" };
console.log(employee);
```

## `Omit<T, K>`

Creates a new type by removing properties.

```typescript
type EmployeeWithoutSalary = Omit<Employee, "salary">;

const employee2: EmployeeWithoutSalary = {
    id: 1,
    name: "Rahul",
    department: "HR"
};

console.log(employee2);
```

## `Record<K, T>`

Creates object types with specific keys.

```typescript
type Roles = "admin" | "user" | "guest";

const permissions: Record<Roles, string> = {
    admin: "Full Access",
    user: "Limited Access",
    guest: "No Access"
};

console.log(permissions);
```

### Record With Objects

```typescript
interface UserInfo {
    name: string;
    age: number;
}

const users: Record<number, UserInfo> = {
    1: { name: "Rohan", age: 20 },
    2: { name: "Rahul", age: 25 }
};

console.log(users);
```

## `Exclude<T, U>`

Removes types from a union.

```typescript
type Status = "success" | "error" | "loading";

type AvailableStatus = Exclude<Status, "loading">;

let status: AvailableStatus;
status = "success";
status = "error";
// status = "loading"; ❌ Error
```

## `Extract<T, U>`

Keeps only matching types.

```typescript
type Permission = "read" | "write" | "delete";

type UserPermission = Extract<Permission, "read" | "write">;

let permission: UserPermission;
permission = "read";
permission = "write";
// permission = "delete"; ❌ Error
```

## `NonNullable<T>`

Removes `null` and `undefined`.

```typescript
type Data = string | null | undefined;

type CleanData = NonNullable<Data>;

let value: CleanData;
value = "TypeScript";
// value = null; ❌ Error
```

## `ReturnType<T>`

Gets the return type of a function.

```typescript
function getUser() {
    return { name: "Rohan", age: 20 };
}

type UserReturn = ReturnType<typeof getUser>;

const returnedUser: UserReturn = { name: "Rahul", age: 25 };
console.log(returnedUser);
```

## `Parameters<T>`

Gets function parameters as a tuple.

```typescript
function createUser(name: string, age: number, active: boolean) {
    return { name, age, active };
}

type UserParameters = Parameters<typeof createUser>;

const params: UserParameters = ["Rohan", 20, true];
console.log(params);
```

## `ConstructorParameters<T>`

Gets constructor parameters.

```typescript
class Person {
    constructor(
        public name: string,
        public age: number
    ) {}
}

type PersonParams = ConstructorParameters<typeof Person>;

const personParams: PersonParams = ["Rohan", 20];
console.log(personParams);
```

## `Awaited<T>`

Extracts resolved value from a `Promise`.

```typescript
type PromiseValue = Awaited<Promise<string>>;

let response: PromiseValue;
response = "Success";
```

### Async Function Example

```typescript
async function fetchUser() {
    return { id: 1, name: "Rohan" };
}

type UserData = Awaited<ReturnType<typeof fetchUser>>;

const data: UserData = { id: 1, name: "Rohan" };
console.log(data);
```

## Creating Custom Utility Types

```typescript
type MyPartial<T> = {
    [K in keyof T]?: T[K];
};

type MyReadonly<T> = {
    readonly [K in keyof T]: T[K];
};

interface Account {
    username: string;
    password: string;
}

type OptionalAccount = MyPartial<Account>;

const account: OptionalAccount = { username: "Rohan" };
console.log(account);
```

## Real World API Example

```typescript
interface ApiUser {
    id: number;
    name: string;
    email: string;
    password: string;
}

// For creating user
type CreateUser = Omit<ApiUser, "id">;

// For public response
type PublicUser = Omit<ApiUser, "password">;

const newUser: CreateUser = {
    name: "Rohan",
    email: "test@gmail.com",
    password: "12345"
};

const publicUser: PublicUser = {
    id: 1,
    name: "Rohan",
    email: "test@gmail.com"
};

console.log(newUser);
console.log(publicUser);
```

## Summary

| Utility | Purpose |
|---|---|
| `Partial<T>` | Makes properties optional |
| `Required<T>` | Makes properties required |
| `Readonly<T>` | Prevent modification |
| `Pick<T, K>` | Select properties |
| `Omit<T, K>` | Remove properties |
| `Record<K, T>` | Create object maps |
| `Exclude<T, U>` | Remove union members |
| `Extract<T, U>` | Keep matching union members |
| `NonNullable<T>` | Remove null and undefined |
| `ReturnType<T>` | Extract function return type |
| `Parameters<T>` | Extract function parameters |
| `ConstructorParameters<T>` | Extract constructor parameters |
| `Awaited<T>` | Extract Promise result |

---

# Modules, Namespaces & tsconfig (Part 10)

Topics covered: Modules · Export · Import · Default Export · Named Export · Namespace · Declaration Files (`.d.ts`) · `tsconfig.json` · Compiler Options · Strict Mode · Module Resolution

## Modules

A module is a file containing TypeScript code that can be shared between different files. Any file containing `import`/`export` is treated as a module.

Example project structure:

```
src/
 ├── math.ts
 ├── user.ts
 └── index.ts
```

## Named Export

Export multiple values from a file.

```typescript
// File: math.ts

export const add = (a: number, b: number) => {
    return a + b;
};

export const subtract = (a: number, b: number) => {
    return a - b;
};
```

## Importing Named Exports

```typescript
// File: index.ts

import { add, subtract } from "./math";

console.log(add(10, 20));
console.log(subtract(20, 10));
```

## Default Export

Only one default export per file.

```typescript
export default function greet() {
    console.log("Hello TypeScript");
}
```

## Import Default Export

```typescript
import greet from "./greet";

greet();
```

## Mixing Default and Named Export

```typescript
export default class User {
    constructor(public name: string) {}
}

export const age = 20;
```

```typescript
// Import
import User, { age } from "./User";

const user = new User("Rohan");

console.log(user);
console.log(age);
```

## Export Everything

```typescript
export * from "./math";
// Imports all exported members.
```

## Type Export

Export only types.

```typescript
export interface UserType {
    name: string;
    age: number;
}

export type ID = string | number;
```

```typescript
// Import Type
import type { UserType, ID } from "./types";
```

## Namespace

Namespace groups related code together. Used before ES Modules became common.

```typescript
namespace MathOperations {
    export function add(a: number, b: number) {
        return a + b;
    }

    export function multiply(a: number, b: number) {
        return a * b;
    }
}

console.log(MathOperations.add(10, 20));
console.log(MathOperations.multiply(5, 5));
```

### Nested Namespace

```typescript
namespace Company {
    export namespace Employee {
        export function details() {
            console.log("Employee Details");
        }
    }
}

Company.Employee.details();
```

## Declaration Files (`.d.ts`)

Declaration files describe types of JavaScript libraries. They contain only type information.

```typescript
// library.d.ts

declare module "library-name" {
    export function hello(name: string): string;
}
```

Used when a JS library has no TypeScript support.

## TypeScript Configuration

`tsconfig.json` controls TypeScript compiler behavior.

```bash
tsc --init
```

### Basic `tsconfig.json`

```json
{
    "compilerOptions": {
        "target": "ES2020",
        "module": "CommonJS",
        "outDir": "./dist",
        "rootDir": "./src",
        "strict": true
    }
}
```

### Important Compiler Options

| Option | Description |
|---|---|
| `target` | Controls JavaScript version output (e.g. `"ES2020"`) |
| `module` | Defines module system: `CommonJS`, `ES6`, `ESNext` |
| `rootDir` | Location of TypeScript files (e.g. `src/`) |
| `outDir` | Location of compiled JavaScript (e.g. `dist/`) |
| `strict` | Enables strict type checking (`strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`) |
| `esModuleInterop` | Improves compatibility between CommonJS and ES Modules |
| `sourceMap` | Creates `.map` files for debugging |
| `declaration` | Creates `.d.ts` files |
| `noUnusedLocals` | Reports unused variables |
| `noUnusedParameters` | Reports unused function parameters |
| `removeComments` | Removes comments from output JavaScript |

## Strict Mode

`"strict": true` enables:

**1. `noImplicitAny`** — Prevents variables from becoming `any` automatically.

```typescript
// function test(value) { } ❌ Error

function test(value: string) {
    console.log(value);
}
```

**2. `strictNullChecks`**

```typescript
let username: string;
// username = null ❌
```

**3. `strictPropertyInitialization`**

```typescript
class Person {
    name: string;

    constructor() {
        this.name = "Rohan";
    }
}
```

## Module Resolution

How TypeScript finds imported files. Two strategies:

1. Classic
2. Node

Modern projects use:
```json
"moduleResolution": "node"
```

## Path Alias

Avoid long imports.

```typescript
// Instead of:
import User from "../../../models/User";

// Use:
import User from "@models/User";
```

```json
// tsconfig.json
{
    "compilerOptions": {
        "baseUrl": "./src",
        "paths": {
            "@models/*": ["models/*"]
        }
    }
}
```

## Project Structure Example

```
my-project/
│
├── src/
│   ├── index.ts
│   ├── models/
│   │     └── User.ts
│   ├── services/
│   │     └── Auth.ts
│   └── utils/
│         └── helper.ts
│
├── dist/
│
├── package.json
├── tsconfig.json
```

## package.json Scripts

```json
{
    "scripts": {
        "build": "tsc",
        "start": "node dist/index.js",
        "dev": "tsc --watch"
    }
}
```

## Summary

**Modules** — ✔ Named Export · ✔ Default Export · ✔ Import · ✔ `Export *` · ✔ Type Export

**Namespaces** — ✔ Namespace · ✔ Nested Namespace

**Declaration Files** — ✔ `.d.ts` Files · ✔ Library Types

**tsconfig.json** — ✔ `target` · ✔ `module` · ✔ `rootDir` · ✔ `outDir` · ✔ `strict` · ✔ `sourceMap` · ✔ `declaration` · ✔ path aliases

---

# Decorators & Advanced TypeScript Features (Part 11)

Topics covered: Decorators · Class Decorators · Method Decorators · Property Decorators · Accessor Decorators · Parameter Decorators · Metadata Reflection · Mixins · Declaration Merging · Module Augmentation · Global Type Declaration

## Decorators

Decorators are special functions that modify or add behavior to classes, methods, properties, accessors, and parameters.

**Syntax:** `@decorator`

Enable decorators in `tsconfig.json`:

```json
{
    "compilerOptions": {
        "experimentalDecorators": true,
        "emitDecoratorMetadata": true
    }
}
```

## Class Decorator

Runs when a class is declared.

```typescript
function Logger(constructor: Function) {
    console.log("Class Created");
}

@Logger
class User {
    name = "Rohan";
}

const user = new User();
// Output: Class Created
```

### Class Decorator Modifying Class

```typescript
function AddTimestamp(constructor: any) {
    constructor.prototype.createdAt = new Date();
}

@AddTimestamp
class Product {
    name: string = "Laptop";
}

const product: any = new Product();
console.log(product.createdAt);
```

## Method Decorator

Used to modify methods. Parameters: `target`, `propertyKey`, `descriptor`.

```typescript
function Log(
    target: any,
    methodName: string,
    descriptor: PropertyDescriptor
) {
    console.log(`Method ${methodName} created`);
}

class Calculator {
    @Log
    add(a: number, b: number) {
        return a + b;
    }
}

const calculator = new Calculator();
console.log(calculator.add(10, 20));
```

### Method Decorator Modifying Behavior

```typescript
function Freeze(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
) {
    descriptor.writable = false;
}

class UserService {
    @Freeze
    login() {
        console.log("Login");
    }
}

const service = new UserService();
service.login();
```

## Property Decorator

Used on class properties.

```typescript
function Required(target: any, propertyKey: string) {
    console.log(`${propertyKey} is required`);
}

class UserModel {
    @Required
    name: string = "";
}
```

## Accessor Decorator

Used on getters and setters.

```typescript
function Validate(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
) {
    console.log("Accessor Decorator");
}

class Account {
    private _balance: number = 0;

    @Validate
    get balance() {
        return this._balance;
    }
}
```

## Parameter Decorator

Runs on method parameters.

```typescript
function Inject(target: any, method: string, parameterIndex: number) {
    console.log("Parameter index:", parameterIndex);
}

class Controller {
    create(@Inject name: string) {
        console.log(name);
    }
}

const controller = new Controller();
controller.create("Rohan");
```

## Decorator Factory

A function returning a decorator.

```typescript
function Description(message: string) {
    return function (constructor: Function) {
        console.log(message);
    };
}

@Description("User Class")
class Customer {}
```

## Metadata Reflection

Metadata stores additional information about classes. Used heavily in Angular, NestJS, and dependency injection.

```bash
npm install reflect-metadata
```

```typescript
import "reflect-metadata";

Reflect.defineMetadata("role", "admin", User);
Reflect.getMetadata("role", User);
```

## Mixins

Mixins combine multiple classes into one.

```typescript
class LoggerMixin {
    log() {
        console.log("Logging");
    }
}

class TimestampMixin {
    timestamp() {
        console.log(new Date());
    }
}

class Service {}

interface Service extends LoggerMixin, TimestampsMixin {}

interface TimestampsMixin {
    timestamp(): void;
}

function applyMixins(derived: any, bases: any[]) {
    bases.forEach(base => {
        Object.getOwnPropertyNames(base.prototype).forEach(name => {
            derived.prototype[name] = base.prototype[name];
        });
    });
}

applyMixins(Service, [LoggerMixin, TimestampMixin]);

const serviceObject = new Service();

(serviceObject as any).log();
(serviceObject as any).timestamp();
```

## Declaration Merging

Same-name declarations merge together.

```typescript
interface UserInfo {
    name: string;
}

interface UserInfo {
    age: number;
}

const userInfo: UserInfo = { name: "Rohan", age: 20 };
console.log(userInfo);
```

### Interface + Class Merging

```typescript
class Person {
    name = "Rohan";
}

interface Person {
    age: number;
}

const person = new Person();
person.age = 20;

console.log(person);
```

## Module Augmentation

Adding new properties to existing modules.

```typescript
declare module "./User" {
    interface User {
        role: string;
    }
}
```

## Global Type Declaration

Create globally available types (`global.d.ts`).

```typescript
declare global {
    interface Window {
        userId: string;
    }
}

export {};
```

## Custom Error Class

```typescript
class ValidationError extends Error {
    constructor(message: string) {
        super(message);
        this.name = "ValidationError";
    }
}

throw new ValidationError("Invalid Data");
```

## Abstract Factory Style

```typescript
interface DatabaseConnection {
    connect(): void;
}

class MongoDB implements DatabaseConnection {
    connect() {
        console.log("MongoDB Connected");
    }
}

class PostgreSQL implements DatabaseConnection {
    connect() {
        console.log("PostgreSQL Connected");
    }
}

function createDatabase(type: string): DatabaseConnection {
    if (type === "mongo") {
        return new MongoDB();
    }
    return new PostgreSQL();
}

const database = createDatabase("mongo");
database.connect();
```

## Summary

**Decorators** — ✔ Class Decorators · ✔ Method Decorators · ✔ Property Decorators · ✔ Accessor Decorators · ✔ Parameter Decorators · ✔ Decorator Factory

**Advanced Features** — ✔ Metadata Reflection · ✔ Mixins · ✔ Declaration Merging · ✔ Module Augmentation · ✔ Global Types · ✔ Custom Errors · ✔ Factory Pattern