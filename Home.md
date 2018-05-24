Welcome to the marcioalmeida wiki!

# Studies about Lambda Java 8

_**Functional interface**_

is an interface that contains only one abstract method.

_**The Arrow operator**_ 

In Java lambda a new arrow operator -> was introduced divides the lambda expression in two parts (n) -> nn The right side specify the action of the lambda expression, in the other words n becames nn

_**Block Lambdas**_ 

When the arrow operator has more than one statement 

MyString reverseStr = (str) -> {

 String result = ""; 

for(int i = str.length()-1; i >= 0; i--) 

result += str.charAt(i); return result;

 };

_**Generic Functional Interfaces**_

A lambda expression cannot be generic but the functional interfaces with his lambda expression can. 

Example from https://medium.freecodecamp.org/learn-these-4-things-and-working-with-lambda-expressions-b0ab36e0fffc 


interface MyGeneric {
 T compute(T t);
} 

public static void main(String args[]){ 
// String version of MyGenericInteface MyGeneric reverse = (str) -> {

String result = "";

 for(int i = str.length()-1; i >= 0; i--) 

result += str.charAt(i); return result; 
};


// Integer version of MyGeneric
MyGeneric<Integer> factorial = (Integer n) -> {

	int result = 1;

	for(int i=1; i <= n; i++)

		result = i * result;		`
	return result;
};
// Output: omeD adbmaL System.out.println(reverse.compute("Lambda Demo"));

// Output: 120
System.out.println(factorial.compute(5))
`

**Lambda Expressions as arguments**

You can pass lambda expression as arguments, but the functional interface type must be compatible with the required  parameter.
 
`interface MyString {

	`String myStringFunction(String str);

}


public static String reverseStr(MyString reverse, String str){

  return reverse.myStringFunction(str);

}`


`public static void main (String args[]) {

	// Block lambda to reverse string

	MyString reverse = (str) -> {

		String result = "";

		
		for(int i = str.length()-1; i >= 0; i--)

			result += str.charAt(i);

		
		return result;

	};


	// Output: omeD adbmaL

	System.out.println(reverseStr(reverse, "Lambda Demo")); 

}`
