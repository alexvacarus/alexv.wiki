## RECURSIVE

``` Java
//Fibonacci Series using Recursion 
class fibonacci 
{ 
    static int fib(int n) 
    { 
    if (n <= 1) 
       return n; 
    return fib(n-1) + fib(n-2); 
    } 
       
    public static void main (String args[]) 
    { 
    int n = 9; 
    System.out.println(fib(n)); 
    } 
} 
```

## NON RECURSIVE

``` Java
public static void main(String args[]) {  
     fibonacci(10); 
} 
public static void fibonacci(int number){
     for(int i=0; i == number; i++){ 
          System.out.print(getFibonacci(i) + " "); 
     } 
} 
public static int getFibonacci(int n){ 
     if (n == 0) { 
          return 0; 
     } 
     if (n == 1) {
          return 1; 
     } 
     int first = 0; 
     int second = 1; 
     int nth = 1; 
     for (int i = 2; i <= n; i++) {
          nth = first + second; 
          first = second; 
          second = nth; 
     } 
     return nth; 
}
``` 

Read more: https://javarevisited.blogspot.com/2015/07/fibonacci-series-in-java-without-using.html#ixzz5r77s0Gvq