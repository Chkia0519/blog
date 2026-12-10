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

- 只做運算的部分

先寫一個簡易的`y = x`函數運算

程式碼
```Java
package homework1;

public class FunctionGraph {

    static double f(double x) {
        return x;
    }

    public static void main(String[] args) {
        System.out.println(f(2));
    }
}
```

執行程式，因為 f(2) `y = 2` 所以答案是 2.0
<img src="/blog/images/j_print2.png" width="100%">

把函式運算改成`y = 2x + 1`


程式碼
```Java
package homework1;

public class FunctionGraph {

    static double f(double x) {
        return 2 * x + 1 ;
    }

    public static void main(String[] args) {
        System.out.println(f(2));
    }
}
}
```

執行程式，因為 f(2) `2 * 2 + 1` 所以答案是 5.0
<img src="/blog/images/j_print3.png" width="100%">

---

- 畫出函式圖形

要先在 `module-info.java` 中匯入繪圖的模組
<img src="/blog/images/j_print1.png" width="100%">

程式碼
```Java
package homework1;

import javax.swing.*;
import java.awt.*;

public class FunctionGraph extends JPanel {

    static double f(double x) {
        return 2 * x + 1;
    }

    // 在畫布上畫圖
    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);

        g.drawLine(20, 200, 380, 200); // 橫向的 x 軸
        g.drawLine(200, 20, 200, 380); // 直向的 y 軸

        g.drawString("x", 380, 195);
        g.drawString("y", 210, 20);
        g.drawString("0", 205, 215);
        
        g.setColor(Color.RED); // 改用紅色畫線

        int y1 = 200 - (int) (f(-2) * 30);
        int y2 = 200 - (int) (f(2) * 30);

        g.drawLine(140, y1, 260, y2); // 連接兩個點
        
    }

    public static void main(String[] args) {
        System.out.println(f(2));

        SwingUtilities.invokeLater(() -> {
            JFrame window = new JFrame("函數圖形");

            FunctionGraph canvas = new FunctionGraph(); // 建立畫布

            canvas.setPreferredSize(new Dimension(400, 400));
            canvas.setBackground(Color.WHITE);

            window.add(canvas);
            window.pack();
            window.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            window.setVisible(true);
        });
    }
}
```

先用`main`來建立一個空白的畫布

`FunctionGraph canvas = new FunctionGraph();` 建立畫布

`window.add(canvas);` 把畫布放進畫框

`window.setVisible(true);` 把畫框顯示出來

在`paintComponent`裡事先寫好畫法，顯示視窗時，`Swing`就會自動呼叫它來畫圖

`g.drawLine(起點的x, 起點的y, 終點的x, 終點的y);` 來設定XY軸

`g.drawString("要顯示的文字", 水平位置, 垂直位置);` 來設定X、Y、0這三個文字分別放在哪裡

`g.setColor(Color.RED)` 也可以改成 `g.setColor(new Color(0xFF0000));` 來指定畫線的顏色的色碼

執行結果

<img src="/blog/images/j_print4.png" width="100%">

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

這邊變數會選擇使用`double` 主要是因為除法的答案可能有小數，所以就沒有選擇使用`int`

如果使用`int`，除法除出來如果有小數，就會直接被捨掉，也不會四捨五入

改用`double`，除髮除出來如果有小數就會被保留