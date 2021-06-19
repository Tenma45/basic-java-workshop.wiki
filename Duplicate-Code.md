## Duplicate Code

***

### ลักษณะ

ส่วนของโค้ดสองส่วนที่เหมือนหรือคล้ายกัน

### สาเหตุ

มักเกิดจากการทำงานร่วมกันเป็นทีม โดยสมาชิกในทีมทำงานคนละส่วนของโปรแกรมในเวลาเดียวกัน  
เมื่อพวกเขาทำงานคนละส่วนอาจทำให้ไม่ได้สังเกตว่าโค้ดที่เพื่อนร่วมทีมเขียนนั้นสามารถนำมาใช้งานได้โดยไม่ต้องเขียนใหม่

### วิธีแก้ไข

ปัญหา Duplicate Code มีหลายรูปแบบ ในที่นี้จะยกตัวอย่างพร้อมมีวิธีแก้ไขในแต่ละกรณี

กรณีที่ 1: ถ้าเจอโค้ดที่ซ้ำกันภายในคลาส แก้ด้วย Extract Method โดยเรียกใช้ Method ใหม่นั้นแทน

```
 void printSalary() {
  System.out.println(fname+" "+lname);
  System.out.println(position);
  System.out.println(salary);
}
 void printContact() {
  System.out.println(fname+" "+lname);
  System.out.println(position);
  System.out.println(phone);
}
```
```
 void printPersonal() {
  System.out.println(fname+" "+lname);
  System.out.println(position);
}
 void printSalary() {
  printPersonal();
  System.out.println(salary);
}
 void printContact() {
  printPersonal();
  System.out.println(phone);
}
```

กรณีที่ 2: ถ้าเจอโค้ดที่ซ้ำกันในสองคลาส แก้ด้วย Extract Super Class โดย extends คลาสนั้นแทน

```
 class Admin {
  ...
  void printName() {
  System.out.println(name);
 }
}
 class Manager {
  ...
  void printName() {
  System.out.println(name);
 }
}
```
```
 class Employee {
 ...
 void printName() {
  System.out.println(name);
 }
}
 class Admin extends Employee {
}
 class Manager extends Employee {
}
```

กรณีที่ 3: ถ้าเจอ Condition หลายส่วนที่ให้ผลลัพธ์ซ้ำกัน แก้ด้วย Consolidate Conditional Expression โดย Merge Condition เหล่านั้น และ Extract Method
```
 void welfareAmount(){
  if(isNewEmployee){
   return 0;
  }
  if(isPartTime){
   return 0;
  }
  if(isPenalty){
   return 0;
  }
}
```
```
 boolean welfareUnreceiveable = isNewEmployee || isPartTime || isPenalty;
 void welfareAmount(){
  if(welfareUnreceiveable){
   return 0;
  }
}
```

กรณีที่ 4: ถ้ามีการเรียกใช้ method เหมือนกันในทุก branch ของ Condition ให้นำ method นั้นมาไว้นอกโดยใช้ Consolidate Duplicate Conditional Fragments
```
 void calculatePrice(){
  if(isPromotion){
   total = 0.8 * price; 
   send();
  }
  if(isWeekend){
   total = 0.9 * price;
   send();
  }
```
```
 void calculatePrice(){
  if(isPromotion){
   total = 0.8 * price; 
  }
  if(isWeekend){
   total = 0.9 * price;
  }
  send();
```
}
