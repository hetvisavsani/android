<?xml version="1.0" encoding="utf-8"?>

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"

&#x20;   xmlns:tools="http://schemas.android.com/tools"

&#x20;   android:id="@+id/main"

&#x20;   android:layout\_width="match\_parent"

&#x20;   android:layout\_height="match\_parent"

&#x20;   android:gravity="center"

&#x20;   android:orientation="vertical"

&#x20;   tools:context=".MainActivity">



&#x20;   <TextView

&#x20;       android:id="@+id/textView"

&#x20;       android:layout\_width="wrap\_content"

&#x20;       android:layout\_height="wrap\_content"

&#x20;       android:text="Hello World!"

&#x20;       android:textSize="20sp"/>



&#x20;   <CheckBox



&#x20;       android:id="@+id/checkbox"

&#x20;       android:layout\_width="wrap\_content"

&#x20;       android:layout\_height="wrap\_content"

&#x20;       android:text="Chande Font Size"

&#x20;       android:textSize="20sp" />



&#x20;   <ToggleButton

&#x20;       android:layout\_width="wrap\_content"

&#x20;       android:layout\_height="wrap\_content"

&#x20;       android:textOff="Increase Font Size"

&#x20;       android:textOn="Decarease Font Size"

&#x20;       />

&#x20;   <Switch

&#x20;       android:layout\_width="wrap\_content"

&#x20;       android:layout\_height="wrap\_content"

&#x20;       android:text="Change font size"

&#x20;       />





</LinearLayout>





package com.sh.myapplication;



import android.os.Bundle;

import android.widget.CheckBox;

import android.widget.CompoundButton;

import android.widget.TextView;

import android.widget.ToggleButton;



import androidx.activity.EdgeToEdge;

import androidx.annotation.NonNull;

import androidx.appcompat.app.AppCompatActivity;

import androidx.core.graphics.Insets;

import androidx.core.view.ViewCompat;

import androidx.core.view.WindowInsetsCompat;



public class MainActivity extends AppCompatActivity {



&#x20;   TextView tv;

&#x20;   CheckBox cb;

&#x20;   ToggleButton tb;



&#x20;   @Override

&#x20;   protected void onCreate(Bundle savedInstanceState) {

&#x20;       super.onCreate(savedInstanceState);

&#x20;       EdgeToEdge.enable(this);

&#x20;       setContentView(R.layout.activity\_main);



&#x20;       tv = findViewById(R.id.textView);

&#x20;       cb= findViewById(R.id.checkbox);

&#x20;       tb = findViewById(R.id.togglButton);

&#x20;       cb.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {

&#x20;           @Override

&#x20;           public void onCheckedChanged(@NonNull CompoundButton buttonView, boolean isChecked) {

&#x20;               if (isChecked)

&#x20;               {

&#x20;                 tv.setTextSize(30);

&#x20;               }

&#x20;               else{

&#x20;                   tv.setTextSize(20);

&#x20;               }

&#x20;           }

&#x20;       });

&#x20;   tb.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {

&#x20;       @Override

&#x20;       public void onCheckedChanged(@NonNull CompoundButton buttonView, boolean isChecked) {

&#x20;           if (isChecked)

&#x20;           {

&#x20;               tv.setTextSize(30);

&#x20;           }

&#x20;           else{

&#x20;               tv.setTextSize(20);

&#x20;           }

&#x20;       }

&#x20;   });



&#x20;   }

}



