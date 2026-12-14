# Café Order Queue

## Project Description
Café Order Queue is a simple console application developed using C# to manage customer orders in a café.

The program uses a Queue data structure to organize orders based on their arrival time.

## Features
- **Add an Order:** Adds a customer name and item to the queue.
- **Input Validation:** Rejects orders if the customer name or item is blank.
- **Serve an Order:** Serves and removes the oldest waiting order.
- **Show Waiting Orders:** Displays all waiting orders from oldest to newest.
- **Display Order Count:** Shows the total number of waiting orders.
- **Empty Queue Handling:** Displays a clear message when there are no orders to serve.

## Technologies Used
- C#
- .NET
- Queue Data Structure
- FIFO (First In, First Out)

## How to Run
1. Clone or download this repository.
2. Open the project in Visual Studio or VS Code.
3. Open the terminal in the project folder.
4. Run:

```bash
dotnet run
```

## Sample Data

| Customer | Item |
|---|---|
| Ahmed | Coffee |
| Sara | Tea |
| Omar | Sandwich |
| Mona | Juice |

## How It Works
The program follows the FIFO principle (First In, First Out).

The `Enqueue()` method adds new orders to the end of the queue, while the `Dequeue()` method removes the oldest order from the front.

If the queue is empty, the program displays a message indicating that no orders are waiting.

## Project Structure

```text
CafeOrderQueue/
├── Program.cs
├── CafeOrderQueue.csproj
└── README.md
```

## Author
Developed as a programming assignment.

**Language:** C#
