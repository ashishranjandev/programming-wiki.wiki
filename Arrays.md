## Given Sum of Two Numbers in Array

Given an array A[] and a number x, check for pair in A[] with sum as x

```c_pp
void quickSort(int * , int, int);
bool hasArrayTwoCandidates(int A[], int arr_size, int sum) {
    int l, r;
    /* Sort the elements */
    quickSort(A, 0, arr_size - 1);
    /* Now look for the two candidates in the sorted
    array*/
    l = 0;
    r = arr_size - 1;
    while (l < r) {
        if (A[l] + A[r] == sum)
            return 1;
        else if (A[l] + A[r] < sum)
            l++;
        else // A[i] + A[j] > sum
            r--;

    }
    return 0;
}
/* Driver program to test above function */
int main() {
    int A[] = {
        1,
        4,
        45,
        6,
        10,
        -8
    };
    int n = 16;
    int arr_size = 6;
    if (hasArrayTwoCandidates(A, arr_size, n))
        printf("Array has two elements with sum 16");
    else
        printf("Array doesn't have two elements with sum 16 ");
    getchar();
    return 0;
}
```