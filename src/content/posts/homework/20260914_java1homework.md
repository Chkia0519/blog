---
title: 115 上 「 Java 程式語言與系統開發」 」 第 1 次平時作業
description:  程式語言與系統開發
pubDatetime: 2026-09-14
tags:
  - Learning
  - homework
  - Java
featured: false
---

<div align="center">

## 國立空中大學 管理與資訊學系

### 115 上 「 Java 程式語言與系統開發」 」 第 1 次平時作業

### 班別：ZZZ002班 學生姓名：張欣容 學號：115xxx969

</div>

#### 1. 請繪出 Java 應用程式開發的流程圖，內容至少包含「撰寫程式」、「編譯程式」及「執行程式」三個步驟，並標示發生「編譯錯誤」或「執行錯誤」時的處理方式，以及各步驟所使用的軟體。請附上自己使用Eclipse 操作 Java 程式的畫面截圖。 (20%)

- 建立一個專案 - homework1
<img src="/blog/images/create1.png" width="100%">

- 建立一個 Class (類別) - HelloJava.java
<img src="/blog/images/create2.png" width="100%">

- Eclipse 自動建立程式的基本範本
<img src="/blog/images/create3.png" width="100%">

- 更改程式碼，且進行編譯和執行，Console 輸出：這是我的第一個 Java 程式
<img src="/blog/images/create4.png" width="100%">

- 流程圖
<img src="/blog/images/create5.png" width="100%">

---

#### 2. 接上題，請說明如何在 Eclipse 中建立、編譯及執行一個 Java 程式。請自行建立一個簡單的 Java 程式，輸出自己的「姓名」及「學號末三碼」，並附上程式碼及 Eclipse 執行結果截圖。 (20%)

流程的截圖都在上題中了

先開啟 Eclipse，選擇 File > New > Java Project，建立一個名為 homework1 的專案

接著在 src 上按右鍵，選擇 New > Class，建立 HelloJava 類別(Class)，並勾選自動產生 main 方法 ( public static void main (String[] args) )

在 main 方法中，使用兩行 System.out.println()，分別輸出自己的姓名及學號末三碼

確認 Project > Build Automatically 已勾選，按 Ctrl + S 儲存後，Eclipse 會自動編譯程式

如果有編譯錯誤，就要依照提示進行修改

最後在程式碼空白處按右鍵，選擇 Run As > Java Application，即可在 Console 內查看執行結果

程式碼
```Java

package homework1;

public class HelloJava {

	public static void main(String[] args) {
		System.out.println("張欣容");
		System.out.println("969");

	}

}

```

執行結果
<img src="/blog/images/nn.png" width="100%">

---

#### 3. 請撰寫一個 Java 圖形程式，可以繪製一個簡單的函數圖形，並繳交程式碼及執行結果截圖。完成後，請將程式修改為繪製 y = 2x + 1 的函數圖形，並附上修改後的程式碼及執行結果截圖。 (30%)





---

#### 4. 請撰寫一個 Java 應用程式，自行設定兩個數字，並分別計算及顯示這兩個數字的加、減、乘、除結果。請繳交程式碼及執行結果截圖。完成後，請將程式中的兩個數字更換為其他數值，再執行一次，並附上修改後的執行結果。 (30%)

程式碼
```Java

package homework1;

public class Calculate {

	public static void main(String[] args) {
		
        double a = 10; // 第一個數字
        double b = 2;  // 第二個數字

        System.out.println("第一個數字：" + a);
        System.out.println("第二個數字：" + b);

        System.out.println("加法：" + (a + b));
        System.out.println("減法：" + (a - b));
        System.out.println("乘法：" + (a * b));
        System.out.println("除法：" + (a / b));
	}

}

```

第一次執行結果
<img src="/blog/images/calculate1.png" width="100%">

第二次執行結果
<img src="/blog/images/calculate2.png" width="100%">
