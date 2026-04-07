# JavaScript এ `for...of` vs `for...in` — কখন কোনটা ব্যবহার করবেন

JavaScript-এ `for...of` এবং `for...in` দেখতে একই রকম হলেও কাজের ক্ষেত্রে এদের ব্যবহার ভিন্ন। নিচে সহজভাবে ব্যাখ্যা ও উদাহরণ দেওয়া হলো।

---

## 🔹 `for...of` — **values (মান) এর জন্য (`On array like object {DOM} -programming hero`)**

👉 যখন আপনি কোনো iterable (array, string, map, set) থেকে **value** নিতে চান তখন `for...of` ব্যবহার করবেন।

### ✅ ব্যবহারযোগ্য ক্ষেত্রে:

* Array
* String
* Map
* Set

### 📌 উদাহরণ:

```js
const fruits = ["apple", "banana", "mango"];

for (const fruit of fruits) {
  console.log(fruit);
}
```

🔸 Output:

```
apple
banana
mango
```

👉 এখানে সরাসরি array এর **value** পাওয়া যাচ্ছে।

---

## 🔹 `for...in` — **keys / index (key/index) এর জন্য (`Loop on an object using -programming hero`)**

👉 যখন আপনি object বা array এর **key/index** নিয়ে কাজ করতে চান তখন `for...in` ব্যবহার করবেন।

### ✅ ব্যবহারযোগ্য ক্ষেত্রে:

* Object
* Array (index দরকার হলে)

### 📌 উদাহরণ (Object):

```js
const user = {
  name: "Rahim",
  age: 25,
  city: "Dhaka"
};

for (const key in user) {
  console.log(key, user[key]);
}
```

🔸 Output:

```
name Rahim
age 25
city Dhaka
```

👉 এখানে `key` হচ্ছে property name।

---

### 📌 উদাহরণ (Array index):

```js
const numbers = [10, 20, 30];

for (const index in numbers) {
  console.log(index);
}
```

🔸 Output:

```
0
1
2
```

👉 এখানে শুধু index পাওয়া যাচ্ছে, value না।

---

## ⚠️ গুরুত্বপূর্ণ পার্থক্য

| বিষয়           | `for...of`      | `for...in`                |
| -------------- | --------------- | ------------------------- |
| কী দেয়         | value           | key / index               |
| Array এর জন্য  | ✅ (recommended) | ⚠️ (avoid if value দরকার) |
| Object এর জন্য | ❌               | ✅                         |
| Iterable দরকার | ✅               | ❌                         |

---

## 🚀 সহজভাবে মনে রাখুন

* 👉 **value দরকার → `for...of`**
* 👉 **key/index দরকার → `for...in`**
* 👉 **object loop → `for...in`**

---

## 💡 Pro Tip

👉 Array loop করার সময় `for...of` ব্যবহার করাই ভালো:

```js
// ❌ avoid
for (let i in arr)

// ✅ better
for (let item of arr)
```

---

## 🔚 উপসংহার

* `for...of` → clean & readable (values এর জন্য)
* `for...in` → object properties বা index এর জন্য

---
