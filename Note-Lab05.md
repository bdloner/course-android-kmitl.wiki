**## Fragment**

คือสิ่งที่เข้ามาช่วยเรื่องหน้าจอ เช่นจอ tablet เริ่มตั้งแต่ android lv 11 Fragment จะอยู่บน viewgroup ของ activity และสามารถนำ fragment มาซ้อนๆกันได้ fragment สามารถยกไปใช้ได้เลยแต่ต้องปรับนิดหน่อย fragmentสร้างได้2แบบคือ

Declaratively - สร้างผ่าน xml Programmatically - สร้างในโค๊ดโดยใช้ fragmentmanager

การสร้าง file --> new --> Fragment --> Fragment(Blank)

ติ๊ก 2 อันล่างออก

การสร้าง Fragment แบบแรก

ใน MainActivity.java

> getSupportFragmentManager()
>                 .beginTransaction()
>                 .add(R.id.FragmentContainer, new MainFragment())
>                 .commit();
ใน activity_main.xml

> <FrameLayout
>         android:id="@+id/FragmentContainer"
>         android:layout_width="368dp"
>         android:layout_height="495dp"
>         app:layout_constraintTop_toTopOf="parent"
>         android:layout_marginTop="8dp"
>         android:layout_marginLeft="8dp"
>         app:layout_constraintLeft_toLeftOf="parent"
>         android:layout_marginRight="8dp"
>         app:layout_constraintRight_toRightOf="parent"
>         app:layout_constraintBottom_toBottomOf="parent"
>         android:layout_marginBottom="8dp"
>         ></FrameLayout>
สร้างแบบที่2 คือใส่

<fragment
...
/>
ได้เลย