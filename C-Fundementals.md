The user is required to have a good understanding of the C fundementals, like the pointer, to study and improve the code. Here we list a few to remind the user.

# Arrays

If you declare an array: double a[1024]; the symbol actually contains the address of a 1024x8 byte memory region that is automatically allocated in the stack (malloc, calloc allocations memory in the heap). Suppost the address of the memory region is 0xFF00. Assignment a[0]=1; puts 1 in memory started at 0xFF00 a[1]=1; puts 1 in memory started at 0xFF08.

Stack is the memory region allocated dynamically when calling a function. All variables reside in stack are automatically deleted when the function returns.

Heap is the memory reservoir. The functions malloc, calloc, realloc reserves memory in the heap while free removes the reservation.

# Pointers

A pointer is a variable that stores the address of a memory region. void *p;

is a basic pointer that just stores the address and can not do any thing about the memory it points to. Its value can be assigned to any other non const vectr or from any vector (1d or 2d).

However, a normal pointer like double *p; also contains information about the memory it points to. More specifically, the compiler know the length of each element so that it can compute the address offset of the elements, just like arrays.

For example: double p; if p contains value of 0xFF00.

p[0]=1;will store a double 1 into memory region at 0xFF00

p[1]=1;will store a double 1 into memory region at 0xFF08 because a double requires 8 bytes.

p=p+1;p will now contain 0xFF08, i.e., points to the next element, instead of 0xFF01

p[0]=1; is strictly equivalent to *p=1; *p means visit the memory pointed by p instead of p itself. p[1]=1; is strictly equivalent to (p+1)=1;



## 1D Pointers

The simplist usage of pointer is to create and index an 1-D array: double *p;.

p=calloc(1024, sizeof(double)); Allocate a memory block of 1024x8 byte and store its address in p.

p[0]=1; will assign 1 to the first number in the array


This is equivalent to using the arrays.

double a[1024]; Declare an 1-D array.

a[0]=1; will assign 1 to the first number in the array. The symbol a is like a constant pointer. We can assign it's value to a constant pointer:

double *const p=a;

p[0]=1;



## Const pointers vs. pointers point to const memory

Beware about a const pointer and pointer that points to constant memory regions:

const double *p;p is a pointer that points to a memory region that can not be changed. Thus p[0]=1; is illegal.

double * const p;p is a constant pointer that can not have its value changed. Thus p=a is illegal, unless you assign at declaration: double *const p=a. However, it is legal to modify the values in the memory p points to: p[0]=1;.


## 2D Pointers

A 2D pointer is like a 1D pointer. It stores the address of a memory region. However, unlike the 1D pointer, the compiler knows some additional infos about the 2D pointer. The compiler knows the length of the first dimension so that is can compute the memory location given 2D index like a[2][3]; double (*p)[2]=calloc(3*2,sizeof(double)) can be used in the same way as double a[3][2]. The last index changes fastest.

The pointer p in our dmat (or cmat) struct points to the allocated memory. It can be cast to a two-d vector to facilitize visiting of the elements. The cast is conveniently done by PDMAT(a,pa) for dmat a, which simply declares a 2-d pointer and assign a->p to it:

double (pa*)[2]=(void*)a->p. a->p is first cast to void * because it is a double * and can not be assigned to double (*)[2] directly. The array elements (ix,jy) can be accessed by pa[iy][ix]. Notice that ix changes fastest.