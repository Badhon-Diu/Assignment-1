<div align="center">
  <img src="https://i.postimg.cc/nMkkFNJt/1763572452.png" alt="1763572452" border="0" width="600" />
</div>


# TypeScript Blog Posts

## 1. Interface vs Type in TypeScript

TypeScript এ **interface** আর **type** দুটোই type define করার জন্য ব্যবহৃত হয়, কিন্তু এদের মধ্যে কিছু গুরুত্বপূর্ণ পার্থক্য আছে।  

## Interface

`interface` সাধারণত **object বা class structure** define করতে ব্যবহার করা হয়।  

```ts
interface Person {
  name: string;
  age: number;
}

const student: Person = { name: "Rahim", age: 22 };


```

### interface এর  কিছু  ফিচার / বৈশিষ্ট্য :

🎈 একাধিক interface merge করা যায়।

🎈 interface থেকে extend করা যায়।



 ## Type Alias

TypeScript এ **Type Alias** দিয়ে আমরা **primitive, union, intersection, tuple** বা object define করতে পারি।  

```ts
type ID = string | number;
type Student = { name: string; age: number };

const s1: Student = { name: "Karim", age: 20 };
const id1: ID = 101;

```

### Type Alias এর  কিছু  ফিচার / বৈশিষ্ট্য :

🎖️ Merge করা যায় না।

🎖️ Union বা intersection তৈরি করা যায়।




# TypeScript Special Types 



## 1. `any` টাইপ
**সবচেয়ে ঢিলা ধরনের টাইপ** — কোনো ভ্যালু-ই যে-কোনো জায়গায় ফেলা যায়, TypeScript কোনো টাইপ-চেক করে না।

```ts
let value: any;

value = 10;      // ঠিক আছে
value = "Hello"; // ঠিক আছে
value = true;    // ঠিক আছে
```
*** এটি TypeScript এর মূল উদ্দেশ্যকে বাতিল করে দেয়।

*** Type safety নেই।

*** সব ধরনের value assign করা যায়।

*** প্রায় JavaScript এর মতো আচরণ করে।



## 2.  `unknown` টাইপ
**unknown হলো any এর মতো flexible, কিন্তু safe।** — unknown টাইপের value assign করা যায়, কিন্তু যতক্ষণ না explicit type check করা হয়েছে, ততক্ষণ অন্য type এ assign করা যায় না।

```ts
let value: unknown;

value = 10;       // ঠিক আছে
value = "Hello";  // ঠিক আছে

let str: string;

// str = value; // ❌ Error: 'unknown' is not assignable to 'string'


if (typeof value === "string") {
  str = value; // ✅ এখন অ্যাসাইন করা যাবে
}
```





## 3.  `never` টাইপ
**never বোঝায় “কোনো value কখনো আসবে না”।** — এটি এমন function বা variable এর জন্য ব্যবহৃত হয় যা কখনো return করবে না বা error throw করবে।

```ts
function error(message: string): never {
  throw new Error(message);
}

function infiniteLoop(): never {
  while (true) {}
}

```


### "never" এর  কিছু   বৈশিষ্ট্য :
♦️ কোনো value রাখে না।

📍 মূলত unreachable code বা exception throwing functions এর জন্য ব্যবহার করা হয়।
