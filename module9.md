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

int stack[5] = {10, 20, 30};
int top = 2;

void display()
{
    if (top == -1)
    {
        printf("Stack is empty");
        return;
    }

    for (int i = top; i >= 0; i--)
    {
        printf("%.0d\n", stack[i]);
    }
}

int main()
{
    display();
    return 0;
}
```
Output:

<img width="458" height="112" alt="image" src="https://github.com/user-attachments/assets/70e97dfd-3c33-4357-8a2f-4a1c08fef4ec" />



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
#include <stdio.h>

float stack[5];
int top = -1;

void push(float value)
{
    if (top == 4)
    {
        printf("Stack Overflow");
    }
    else
    {
        top++;
        stack[top] = value;
        printf("%.2f pushed into stack\n", value);
    }
}

int main()
{
    push(10.5);
    push(20.5);
    push(30.5);

    return 0;
}
```

Output:

<img width="456" height="131" alt="image" src="https://github.com/user-attachments/assets/6a6a2853-1cd1-40fb-868b-b3046f790f1a" />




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

int queue[5] = {10, 20, 30};
int front = 0;
int rear = 2;

void display()
{
    if (front == -1)
    {
        printf("Queue is empty");
        return;
    }

    for (int i = front; i <= rear; i++)
    {
        printf("%d ", queue[i]);
    }
}

int main()
{
    display();
    return 0;
}
```
Output:

<img width="458" height="113" alt="image" src="https://github.com/user-attachments/assets/565648dd-c192-4bf8-a8ee-6ba8af3e90a8" />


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

float queue[5];
int front = -1;
int rear = -1;

void enqueue(float value)
{
    if (rear == 4)
    {
        printf("Queue is full\n");
    }
    else
    {
        if (front == -1)
            front = 0;

        rear++;
        queue[rear] = value;

        printf("%.2f inserted\n", value);
    }
}

int main()
{
    enqueue(10.5);
    enqueue(20.5);
    enqueue(30.5);

    return 0;
}
```
Output:

<img width="458" height="143" alt="image" src="https://github.com/user-attachments/assets/0de8c156-0235-4cdc-be17-9277664e710f" />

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

int queue[5] = {10, 20, 30};
int front = 0;
int rear = 2;

void dequeue()
{
    if (front == -1)
    {
        printf("Queue is empty");
    }
    else
    {
        printf("Deleted element: %d\n", queue[front]);
        front++;

        if (front > rear)
        {
            front = -1;
            rear = -1;
        }
    }
}

int main()
{
    dequeue();
    dequeue();

    return 0;
}
```
Output:

<img width="459" height="120" alt="image" src="https://github.com/user-attachments/assets/386d9674-e3ec-43fe-a116-84ddf05b0cfa" />


Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
