**If a constructor never returns a value, then how can an object of the class be created?**
* Constructor returns the address of the space allocated in the heap memory and that space is of no type at compile time.
* It allocates the memory at run time and hence declare the type as of the user-defined class.
* It cannot return void as it always returns the address of the space allocated in the heap.