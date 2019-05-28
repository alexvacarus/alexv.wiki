[HackerRank Bubble Sort](https://www.hackerrank.com/challenges/ctci-bubble-sort/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=sorting)

### LINEAR
```java
static void bubbleSort(int[] arr) {
   int n = arr.length;  
   int temp = 0;  
   for(int i=0; i < n; i++) {  
      for(int j=1; j < (n-i); j++) {  
         if(arr[j-1] > arr[j]) {  
            //swap elements  
            temp = arr[j-1];  
            arr[j-1] = arr[j];  
            arr[j] = temp;  
         }  
       }  
    }  
}  
```

### RECURSIVE
```java
static void bubbleSort(int arr[], int n) 
    { 
        // Base case 
        if (n == 1) 
            return; 
       
        // One pass of bubble sort. After 
        // this pass, the largest element 
        // is moved (or bubbled) to end. 
        for (int i=0; i<n-1; i++) 
            if (arr[i] > arr[i+1]) 
            { 
                // swap arr[i], arr[i+1] 
                int temp = arr[i]; 
                arr[i] = arr[i+1]; 
                arr[i+1] = temp; 
            } 
       
        // Largest element is fixed, 
        // recur for remaining array 
        bubbleSort(arr, n-1); 
    } 
``` 