# Bubblesort
def bubblesort(arr):     n=len(arr)     for i in range(n-1,-1,-1):        for j in range(i):            if arr[j]&lt;arr[i]:               arr[i],arr[j]=arr[i],arr[j]     return arr arr=[3,5,1,8,7,2,10,4,9]     print (bubblesort(arr))
