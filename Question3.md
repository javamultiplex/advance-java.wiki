### Question 3: What is the extra code compiler adds during compilation? 
***
<table>

<tr>
<th>
S.No
</th>
<th>
Programmer's code
</th>
<th>
Compiler's code
</th>
</tr>
<tr>
<td>1</td>
<td>

``` java
class Test {

}
```

</td>
<td>

``` java
class Test extends java.lang.Object{

	Test() {
		super();
	}

}
```

</td>
</tr>
<tr>
<td>2</td>
<td>

``` java
public class Test {

}
```

</td>
<td>

``` java
public class Test extends java.lang.Object{

	public Test() {
		super();
	}

}
```

</td>
</tr>
<tr>
<td>3</td>
<td>

``` java
public class Test {

	void Test() {

	}

}
```

</td>
<td>

``` java
public class Test extends java.lang.Object{

	void Test() {

	}

	public Test() {
		super();
	}

}
```

</td>
</tr>
<tr>
<td>4</td>
<td>

``` java
public class Test {

	public Test(int i) {

	}

}
```

</td>
<td>

``` java
public class Test extends java.lang.Object{

	public Test(int i) {
		super();
	}

}

```

</td>
</tr>
<tr>
<td>5</td>
<td>

``` java
public class Test {

	public Test(int i) {
		super();
	}

}

```

</td>
<td>

``` java
public class Test extends java.lang.Object{

	public Test(int i) {
		super();
	}

}

```

</td>
</tr>
<tr>
<td>6</td>
<td>

``` java
public class Test {

	public Test() {
		this(10);
	}

	public Test(int i) {

	}

}


```

</td>
<td>

``` java
public class Test extends java.lang.Object{

	public Test() {
		this(10);
	}

	public Test(int i) {
		super();
	}

}

```

</td>
</tr>
<tr>
<td>7</td>
<td>

``` java
public class Test {

	int x = 10;

	public void m1() {
		System.out.println(x);
	}

	public static void main(String[] args) {
		Test test = new Test();
		test.m1();
	}

}

```

</td>
<td>

``` java
public class Test extends java.lang.Object{

	int x = 10;

	public void m1() {
		System.out.println(this.x);
	}

	public static void main(String[] args) {
		Test test = new Test();
		test.m1();
	}

}

```

</td>
</tr>
<tr>
<td>8</td>
<td>

``` java
public class Test {

	int x = 10;

	public void m1() {
		m2();
	}

	public void m2() {

	}

	public static void main(String[] args) {
		Test test = new Test();
		test.m1();
	}

}

```

</td>
<td>

``` java
public class Test extends java.lang.Object{

	int x = 10;

	public void m1() {
		this.m2();
	}

	public void m2() {

	}

	public static void main(String[] args) {
		Test test = new Test();
		test.m1();
	}

}


```

</td>
</tr>
</table>

**Note:**

1. If our class doesn't extend any other class then compiler will add ```extends java.lang.Object```.
2. If our class doesn't contain any constructor then compiler will add **default constructor**.
3. The first line in every constructor should be either **super()** or **this()**. If we are not writing anything then compiler will add *super()*;
4. If we are accessing any instance member directly inside instance area then compiler will add *this*.

**Example - Convert Given code to Compiler specific code.**

``` java

public class Test {

	int x = 10;

	public void m1() {
		System.out.println(x);
	}

	public static void main(String[] args) {
		Test test = new Test();
		test.m1();
	}

}

```

**Compiler Code**

``` java

public class Test extends java.lang.Object {

	int x = 10;

	public Test() {
		super();
	}

	public void m1() {
		System.out.println(this.x);
	}

	public static void main(String[] args) {
		Test test = new Test();
		test.m1();
	}

}

```


### References:

1. https://www.youtube.com/watch?v=7AUuUKCh6TY&index=9&list=PLd3UqWTnYXOnQNQEp2X_FoVNXxSCNgGRP
2. https://www.youtube.com/watch?v=PpdrrQIIDDw&list=PLd3UqWTnYXOnQNQEp2X_FoVNXxSCNgGRP&index=10