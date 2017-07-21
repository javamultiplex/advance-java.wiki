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
class Test {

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
public class Test {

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
public class Test {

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
public class Test {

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
public class Test {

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
public class Test {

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
public class Test {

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
public class Test {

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
