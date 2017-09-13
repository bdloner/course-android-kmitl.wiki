### _**INTENT AND FILTER (การรับค่าและส่งค่าจากอีกหน้าไปอีกหน้า)**_

Intent --> เป็นคำสั่งเปิดจากหน้านึงไปอีกหน้า หรือจากแอพนึงไปอีกแอพ โดยแยกเป็น

EXPLICIT INTENT คือ อยู่ในappเดียวกัน

> Intent intent = new Intent(MainActivity.this, SecondActivity.class);
> startActivity(intent);

แต่ถ้าจะกลับไปก่อนหน้านี้ใช้คำสั่ง

> finish();

IMPLICIT INTENT คือ จะส่งไปที่ android system ก่อนหลังจากนั้นจะเช็คเงื่อนไข เช่นถ้าตรงกับ youtube จะลิงค์ไปที่ youtube แต่ถ้ามีตรงมากกว่า 1 แอป ระบบจะให้เลือกว่าจะไปแอพไหน
Extra คือค่าที่จะส่งข้ามแอพโดยจะเก็บเป็น key and value Ex. key = x, value = 30 และแอพที่รับก็จะรับตาม key

โค๊ดส่งค่า Extra

> intent.putExtra("xValue", 30);

โค๊ดรับค่า Extra

> int x = getIntent().getIntExtra("xValue", 0); // โดย 0 คือค่า default ถ้าไม่มีการส่งค่ามาค่าจะเป็น 0

SERIALIZABLE คือการ copy เป็น object แล้วใส่ Extra แล้วส่งไปที่ secondActivity จากนั้น secondActivity จะรับเป็น SERIALIZABLE แล้วก็จะ cast ค่าเป็น object ที่ส่งมา

โค๊ดส่งค่า SERIALIZABLE // จาก mainActivity

> final DotSerializable dotSerializable = new DotSerializable();
> dotSerializable.setCenterX(150);
> dotSerializable.setCenterY(150);
> dotSerializable.setColor(Color.RED);
> dotSerializable.setRadius(30);
> intent.putExtra("dotSerializable", dotSerializable); // บรรทัดนี้เอาไว้ใน onClick อยู่ระหว่าง Intent และ startActivity
> โค๊ดรับค่า SERIALIZABLE // จาก secondActivity

> dotSerializable = (DotSerializable) getIntent().getSerializableExtra("dotSerializable");
> tvDot.setText("CenterX : " + dotSerializable.getCenterX() +
>               "CenterY : " + dotSerializable.getCenterY() +
>               "Radius : " + dotSerializable.getRadius());
> tvDot.setTextColor(dotSerializable.getColor()); // ผลลัพธ์คือ CenterX : 150 CenterY : 150 และมีสีแดง
> โค๊ดในไฟล์ DotSerializable ต้องมี เพิ่ม Getter&Setter

PARCELABLE คล้ายๆ SERIALIZABLE แต่ทำงานเร็วกว่า SERIALIZABLE โดยPARCELABLEจะเอาแค่ค่า value มาโดยเรียงตามลำดับ แล้วส่งลง Extra แล้วเวลารับก็จะเอาทีละตัวๆมาใช้งานตามลำดับ

โค๊ดส่งค่า PARCELABLE // จาก mainActivity

> final DotParcelable dotParcelable = new DotParcelable(150, 150, 50); // ส่งผ่าน constructor
> intent.putExtra("dotParcelable", dotParcelable); // บรรทัดนี้เอาไว้ใน onClick อยู่ระหว่าง Intent และ startActivity
> โค๊ดรับค่า PARCELABLE // จาก secondActivity

> DotParcelable dotParcelable = getIntent().getParcelableExtra("dotParcelable");
> tvDot.setText("CenterX : " + dotParcelable.getCenterX() +
>               "CenterY : " + dotParcelable.getCenterY() +
>               "Radius : " + dotParcelable.getRadius());
โค๊ดในไฟล์ DotParcelable ต้องมี เพิ่ม Parcelable, constructor, แสดงString

เทียบระหว่าง SERIALIZABLE และ PARCELABLE

PARCELABLE เหมาะกับ android กว่า SERIALIZABLE และ PARCELABLE ไม่เปลือง memory และทั้งคู่เป็นการส่งทางเดียวส่งแล้วจบ แต่ถ้าอยากจะส่งกลับจะต้องเขียนเอง

Homework Lab04
- กดปุ่มแชร์ เพื่อแชร์รูปลง facebook