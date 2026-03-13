# Queue implementation using array (list)

queue = []
max_size = 5

def enqueue():
    if len(queue) >= max_size:
        print("Queue Overflow")
    else:
        item = int(input("Enter element: "))
        queue.append(item)
        print(item, "inserted into queue")

def dequeue():
    if len(queue) == 0:
        print("Queue Underflow")
    else:
        item = queue.pop(0)
        print(item, "removed from queue")

def display():
    if len(queue) == 0:
        print("Queue is empty")
    else:
        print("Queue elements:", queue)

while True:
    print("\n1.Enqueue  2.Dequeue  3.Display  4.Exit")
    choice = int(input("Enter choice: "))

    if choice == 1:
        enqueue()
    elif choice == 2:
        dequeue()
    elif choice == 3:
        display()
    elif choice == 4:
        break
    else:
        print("Invalid choice")# Data-structure-practical-program-26
