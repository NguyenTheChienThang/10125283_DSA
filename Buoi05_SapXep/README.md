Input: [5,2,3,1]
Output: [1,2,3,5]

Giải thuật : Insertion Sort

mã giả: 

InsertionSort(a,n)
lập với i từ 1 đến n-1  
key <- a [i]
j <- i - 1
trong khi j >= 0 và a[j] > key
a[j+1] <- a[j]
j <- j - 1
a[j+1] <- key

mã chạy chương trình : 
        
        
   pulic static void Insertionsort(double[] a)
   {
    double key =a[i];
    int j = i - 1
    while (j >= && a[j] > key)
    {
        a[j + 1] = a[j]
        j--;
    }
    a[j + 1] = key
   }