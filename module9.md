EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

Aim:
To write a C program to display stack elements using an array.
Algorithm:
1.	Include Necessary Header Files
2.	Declare Global Variables
3.	Define the Display Function
4.	Main Function (or Other Relevant Code)
5.	Initialize the stack and top as needed.
6.	Perform stack operations (push, pop, etc.).
7.	Use the display function to visualize the stack's contents
 
Program:
```

#include <stdio.h>
#define SIZE 5

int stack[SIZE], top = -1;

void display()
{
    int i;

    if(top == -1)
    {
        printf("Stack is empty");
    }
    else
    {
        printf("Stack elements are:\n");

        for(i = top; i >= 0; i--)
        {
            printf("%d\n", stack[i]);
        }
    }
}

int main()
{
    stack[++top] = 10;
    stack[++top] = 20;
    stack[++top] = 30;

    display();

    return 0;
}
```

Output:

<img width="1337" height="597" alt="image" src="https://github.com/user-attachments/assets/7ead917f-6498-4f4f-b749-058b349ad5bb" />

Result:
Thus, the program to display stack elements using an array is verified successfully.
 

EXP NO:12  PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY.
Aim:
To create a C program to push the given element in to a stack using array.
Algorithm:
1.	Declare global variables for the stack size, top index, and the stack itself.
2.	Define the push function to add a floating-point number to the stack.
3.	Initialize the stack size, top index, and the stack itself.
4.	Call the push function as needed.
 
Program:
```
int size=3,top=-1;
float stack[100];
void push (float data)
{
    if(top==size-1)
    {
        printf("stack is full\n");
    }
    else
    {
        top=top+1;
        stack[top]=data;
    }
}
```

Output:
<img width="448" height="577" alt="image" src="https://github.com/user-attachments/assets/bea45c7d-9b6b-47ee-9481-9914ac996025" />


Result:
Thus, the program to push the given element in to a stack using array is verified successfully


 
EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.
Aim:
To write a C program to display queue elements using array

Algorithm:
1.	Declare global variables for the queue, rear, front, and iteration.
2.	Define the display function to print the elements of the queue.
3.	Initialize the queue, rear, and front as needed.
4.	Call the display function and perform other queue operations as needed.
 
Program:
```

#include <stdio.h>
#define SIZE 5

float stack[SIZE];
int top = -1;

void push(float value)
{
    if(top == SIZE - 1)
    {
        printf("Stack Overflow\n");
    }
    else
    {
        top++;
        stack[top] = value;
        printf("Element pushed successfully\n");
    }
}

void display()
{
    int i;

    for(i = top; i >= 0; i--)
    {
        printf("%.2f\n", stack[i]);
    }
}

int main()
{
    float value;

    printf("Enter an element: ");
    scanf("%f", &value);

    push(value);

    printf("Stack elements:\n");
    display();

    return 0;
}

```

Output:
<img width="1297" height="585" alt="image" src="https://github.com/user-attachments/assets/287e2ac5-2122-4f11-9dd1-d47bf52c3a4f" />


Result:
Thus, the program to display queue elements using array is verified successfully.


 
EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY.
Aim:
To write a C program to insert elements in queue using array.

Algorithm:
1.	Declare global variables for the size, rear, front, and the queue itself.
2.	Define the enqueue function to add a float to the queue.
3.	Initialize the rear, front, and size of the queue as needed.
4.	Call the enqueue function as needed.

Program:

```


#include <stdio.h>
#define SIZE 5

float queue[SIZE];
int front = -1, rear = -1;

void enqueue(float value)
{
    if(rear == SIZE - 1)
    {
        printf("Queue Overflow\n");
    }
    else
    {
        if(front == -1)
            front = 0;

        rear++;
        queue[rear] = value;

        printf("Element inserted successfully\n");
    }
}

void display()
{
    int i;

    printf("Queue elements are:\n");

    for(i = front; i <= rear; i++)
    {
        printf("%.2f\n", queue[i]);
    }
}

int main()
{
    float value;

    printf("Enter an element: ");
    scanf("%f", &value);

    enqueue(value);

    display();

    return 0;
}
```

Output:

<img width="1242" height="490" alt="image" src="https://github.com/user-attachments/assets/971e0eb8-0feb-44fb-8e0a-547a200a43cf" />


Result:
Thus, the program to insert elements in queue using array is verified successfully.



 
EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY



Aim:

To create a function in C that deletes an element from a queue implemented using an array.

Algorithm:

1.	Check if the Queue is Empty
o	If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.
2.	Delete the Front Element
o	If the queue is not empty, the element at the front index is deleted.
o	Increment the front pointer by 1 to remove the element and point to the next element in the queue.
3.	Check if the Queue Becomes Empty After Deletion:
o	After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.
4.	End the Function.



Program:
```

#include <stdio.h>
#define SIZE 5

int queue[SIZE];
int front = -1, rear = -1;

void enqueue(int value)
{
    if(rear == SIZE - 1)
    {
        printf("Queue is full\n");
    }
    else
    {
        if(front == -1)
            front = 0;

        queue[++rear] = value;
    }
}

void delete()
{
    if(front == -1)
    {
        printf("Queue is empty\n");
    }
    else
    {
        printf("Deleted element: %d\n", queue[front]);

        front++;

        if(front > rear)
        {
            front = rear = -1;
        }
    }
}

void display()
{
    int i;

    if(front == -1)
    {
        printf("Queue is empty\n");
    }
    else
    {
        printf("Queue elements are:\n");

        for(i = front; i <= rear; i++)
        {
            printf("%d\n", queue[i]);
        }
    }
}

int main()
{
    enqueue(10);
    enqueue(20);
    enqueue(30);

    printf("Before deletion:\n");
    display();

    delete();

    printf("After deletion:\n");
    display();

    return 0;
}
```

Output:
<img width="1221" height="576" alt="image" src="https://github.com/user-attachments/assets/c1882575-33a0-444c-9adb-dea5d71886bb" />


Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
