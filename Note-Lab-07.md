## Retrofit

หลักการทำงาน credit by. akexorcist.com
สามารถใช้ร่วมกันกับ Okhttp ได้(เจ้าของเดียวกัน)
1.ขอ Permission

> <uses-permission android:name="android.permission.INTERNET" />

อันนี้ถือว่าสำคัญมาก

2.สร้าง Layout เพื่อกรอก Github username

activity_main.xml (form)

![](https://cdn-images-1.medium.com/max/800/1*1xn3PMAfa6GnbbkrxcTHsg.png)

activity_main.xml (progress)

![](https://cdn-images-1.medium.com/max/800/1*vq8i0Bl8cj_5-OdNFdxWYg.png)

activity_main.xml (result)

![](https://cdn-images-1.medium.com/max/800/1*6k8zzt52TxQcu0VdmS_wsQ.png)

3. Add dependency

> depedencies{

>   //retrofit2
>   compile 'com.squareup.retrofit2:retrofit:2.2.0'

>   //gson converter by retrofit
>   compile 'com.squareup.retrofit2:converter-gson:2.2.0'

> }

ตัวแรกเป็น retrofit จะทำให้เราสามารถใช้คำสั่งต่างๆของ retrofit ได้ 
ตัวที่สอง เป็น Gson converter ไว้สำหรับแปลง Json จาก Server ให้อยู่ในรูป Java(POJO)
4.findViewById และ setOnClick ให้กับ button

> private LinearLayout layoutForm;
> private LinearLayout layoutProgress;
> private LinearLayout layoutResult;
> private EditText edUsername;
> private Button btSend;
> private TextView tvResult;

> @Override
> protected void onCreate(Bundle savedInstanceState) {
>   setContentView();
>   initInstance()
> }

> private void initInstance() {  
>   //Layout Form
>   layoutForm = (LinearLayout) findViewById(R.id.layoutForm);
>   edUsername = (EditText) findViewById(R.id.edUsername);
>   btSend= (Button) findViewById(R.id.btSend);
>   //Layout Progress
>   layoutProgress = (LinearLayout) findViewById(R.id.layoutProgress);
>   //Layout Result
>   layoutResult = (LinearLayout) findViewById(R.id.layoutResult);
>   tvResult = (TextView) findViewById(R.id.tvResult);
>   //setOnClick
>   btOk.setOnClickListener(onBtSendClickListener);
> }


