⭐ TypeScript Interview Questions – Bangla Answers (Updated & Improved)
১. TypeScript-এ Interfaces এবং Types-এর পার্থক্য

TypeScript-এ interface এবং type—দুটিই ব্যবহৃত হয় একটি অবজেক্ট বা ডেটার কাঠামো নির্ধারণ করতে। কাজ অনেকটা মিল থাকলেও, বাস্তবে এদের মধ্যে গুরুত্বপূর্ণ পার্থক্য রয়েছে।

🔹 Interface কী?

interface সাধারণত অবজেক্টের স্ট্রাকচার বা ক্লাসের নকশা তৈরির জন্য ব্যবহার করা হয়।

Interface-এর বৈশিষ্ট্য:

শুধুমাত্র object structure বর্ণনা করতে পারে।

Interface কে extends করে নতুন interface তৈরি করা যায়।

একই নামে বারবার interface declare করলে স্বয়ংক্রিয়ভাবে merge হয়ে যায়।

ক্লাসে implements করে ব্যবহার করা সহজ।

উদাহরণ:
interface User {
  name: string;
  age: number;
}

interface User {
  email: string; // Merge হবে
}

// Output merged:
// { name: string; age: number; email: string }

🔹 Type Alias কী?

type alias একটু বেশি flexible—এটা শুধু object নয়, বরং union, tuple, primitive, function—সবকিছুই প্রতিনিধিত্ব করতে পারে।

Type Alias-এর বৈশিষ্ট্য:

Object ছাড়াও complex types তৈরিতে ব্যবহার করা যায়।

একই নামে বারবার type declare করলে error হয় (merge হয় না)।

একাধিক টাইপ মিলিয়ে নতুন টাইপ তৈরি করতে intersection (&) ব্যবহার করা হয়।

Function type সংজ্ঞায়িত করতেও খুব উপযোগী।

উদাহরণ:
type User = {
  name: string;
  age: number;
};

// Error: Duplicate type name allowed নয়
// type User = {...}
