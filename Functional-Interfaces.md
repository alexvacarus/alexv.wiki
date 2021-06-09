* A functional interface is an interface with one single abstract method (default methods do not count), no more, no less.

* Where an instance of such an interface is required, a Lambda Expression can be used instead. More formally put: Functional interfaces provide target types for lambda expressions and method references.

* The arguments and return type of such an expression directly match those of the single abstract method.

* For instance, the Runnable interface is a functional interface, so instead of:

``` Java
Thread thread = new Thread(new Runnable() {
    public void run() {
        System.out.println("Hello World!");
    }
});
```

* We could simply do:

``` Java
Thread thread = new Thread(() -> System.out.println("Hello World!"));
```