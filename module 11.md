EXP NO:21 C PROGRAM TO CREATE A FUNCTION TO FIND THE GREATEST NUMBER Aim: To write a C program to create a function to find the greatest number

Algorithm:

Include the necessary header #include <stdio.h>.
Use a series of if and else if statements to compare the values and return the maximum among them.
Declare variables n1, n2, n3, n4, and greater to store user input and the result.
Use scanf to take four integers as input.
Call the max_of_four function with the input integers and store the result in the greater variable
Program:
~~~

#include <stdio.h>

int max_of_four(int a, int b, int c, int d)
{
    if(a >= b && a >= c && a >= d)
        return a;
    else if(b >= a && b >= c && b >= d)
        return b;
    else if(c >= a && c >= b && c >= d)
        return c;
    else
        return d;
}

int main()
{
    int n1, n2, n3, n4, greater;

    printf("Enter four numbers: ");
    scanf("%d %d %d %d", &n1, &n2, &n3, &n4);

    greater = max_of_four(n1, n2, n3, n4);

    printf("Greatest number = %d", greater);

    return 0;
}
~~~
Output:<img width="1092" height="486" alt="image" src="https://github.com/user-attachments/assets/39ce5d50-edbe-4454-a52e-06d7960174a1" />


Result: Thus, the program that create a function to find the greatest number is verified successfully.

EXP NO:22 C PROGRAM TO PRINT THE MAXIMUM VALUES FOR THE AND, OR AND XOR COMPARISONS Aim: To write a C program to print the maximum values for the AND, OR and XOR comparisons

Algorithm:

Define a function calculate_the_max that takes two integers n and k as parameters.
Declare variables a, o, and x to store the maximum values for AND, OR, and XOR operations, respectively.
Use nested loops to iterate through pairs of integers (i, j) from 1 to n.
Within the loops, check conditions for AND, OR, and XOR operations and update the corresponding maximum values (a, o, x).
Declare variables n and k to store user input.
Use scanf to take two integers as input.
Call the calculate_the_max function with input values.
Program:

~~~
#include <stdio.h>

void calculate_the_max(int n, int k)
{
    int i, j;
    int a = 0, o = 0, x = 0;

    for(i = 1; i <= n; i++)
    {
        for(j = i + 1; j <= n; j++)
        {
            if((i & j) < k && (i & j) > a)
                a = i & j;

            if((i | j) < k && (i | j) > o)
                o = i | j;

            if((i ^ j) < k && (i ^ j) > x)
                x = i ^ j;
        }
    }

    printf("%d\n%d\n%d\n", a, o, x);
}

int main()
{
    int n, k;

    printf("Enter n and k: ");
    scanf("%d %d", &n, &k);

    calculate_the_max(n, k);

    return 0;
}
~~~
Output: <img width="1097" height="477" alt="image" src="https://github.com/user-attachments/assets/9d0512a4-8ae0-4da8-bddf-60aa5e01bef9" />


Result: Thus, the program to print the maximum values for the AND, OR and XOR comparisons is verified successfully.

EXP NO:23 C PROGRAM TO WRITE THE LOGIC FOR THE REQUESTS Aim: To write a C program to write the logic for the requests

Algorithm:

Declare variables noshel and noque to store the number of shelves and the number of queries, respectively.
Use scanf to take two integers as input for the number of shelves and queries.
Declare a 2D array shelarr to represent shelves and books, and an array nobookarr to store the number of books on each shelf.
Declare variables k and c to keep track of the book index and the total number of books.
Use a for loop to iterate over the queries.
Program:
~~~
#include <stdio.h>

int main()
{
    int noshel, noque;
    int shelarr[100][100] = {0};
    int nobookarr[100] = {0};
    int type, x, y, z, i;

    printf("Enter number of shelves: ");
    scanf("%d", &noshel);

    printf("Enter number of queries: ");
    scanf("%d", &noque);

    for(i = 0; i < noque; i++)
    {
        printf("Enter query type: ");
        scanf("%d", &type);

        if(type == 1)
        {
            scanf("%d %d", &x, &y);

            shelarr[x][nobookarr[x]] = y;
            nobookarr[x]++;
        }
        else if(type == 2)
        {
            scanf("%d", &x);

            printf("%d\n", nobookarr[x]);
        }
        else if(type == 3)
        {
            scanf("%d %d", &x, &y);

            printf("%d\n", shelarr[x][y]);
        }
    }

    return 0;
}
~~~
Output:<img width="1018" height="262" alt="image" src="https://github.com/user-attachments/assets/728194a0-a732-4601-8229-e62d169feb86" />


Result: Thus, the program to write the logic for the requests is verified successfully.

EXP NO:24 C PROGRAM PRINT THE SUM OF THE INTEGERS IN THE ARRAY. Aim: To write a C program print the sum of the integers in the array.

Algorithm:

Declare a variable n to store the number of integers.
Use scanf to take an integer n as input.
Declare an array a of size n to store the integers.
Declare a variable sum and initialize it to zero.
Use a for loop to iterate n times:
Use scanf to input each integer and add it to the sum.
Print the final sum using printf.
Program:

~~~
#include <stdio.h>

int main()
{
    int n, i, sum = 0;
    int a[100];

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter array elements:\n");

    for(i = 0; i < n; i++)
    {
        scanf("%d", &a[i]);
        sum = sum + a[i];
    }

    printf("Sum of array elements = %d", sum);

    return 0;
}
~~~
Output: <img width="1106" height="431" alt="image" src="https://github.com/user-attachments/assets/d83fae8d-049e-45d4-a09b-da27369e5dcf" />


Result: Thus, the program prints the sum of the integers in the array is verified successfully.

EXP NO 25: C PROGRAM TO COUNT THE NUMBER OF WORDS IN A SENTENCE

Aim:

To write a C program that counts the number of words in a given sentence.

Algorithm:

Input the sentence: Take a sentence from the user.
Initialize a counter variable: This will keep track of the number of words.
Process each character of the sentence: o Iterate through the sentence, checking each character. o If a character is not a space, it may belong to a word. If it's the first non-space character after a space or at the start, increment the word count.
Handle spaces and punctuation: Skip over spaces, punctuation marks, and consider each word as a sequence of characters separated by spaces.
Display the result: After processing the sentence, output the total word count.
Program:
~~~

#include <stdio.h>
#include <ctype.h>

int main()
{
    char str[200];
    int i, count = 0;
    int inWord = 0;

    printf("Enter a sentence: ");
    fgets(str, sizeof(str), stdin);

    for(i = 0; str[i] != '\0'; i++)
    {
        if(!isspace((unsigned char)str[i]))
        {
            if(inWord == 0)
            {
                count++;
                inWord = 1;
            }
        }
        else
        {
            inWord = 0;
        }
    }

    printf("Number of words = %d", count);

    return 0;
}
~~~
Output: <img width="1103" height="437" alt="image" src="https://github.com/user-attachments/assets/10809f9e-43ad-455d-bfc9-7a1d8fa8e9fd" />


Result:

Thus, the program that counts the number of words in a given sentence is verified successfully.
