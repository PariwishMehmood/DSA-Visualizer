# DSA-Visualizer
Interactive Data Structures and Algorithms Visualizer
# DSA Visualizer

An interactive, web-based application that visually demonstrates fundamental Data Structures and Algorithms using HTML, CSS, and JavaScript.

## Overview

DSA Visualizer is designed to make learning Data Structures and Algorithms easier by providing real-time visual representations of different data structures and their operations.

The application implements core data structures from scratch using JavaScript and displays their internal behavior through an interactive visual interface. It also demonstrates graph traversal algorithms through step-by-step animations.

## Features

- Interactive visualization of fundamental data structures.
- Real-time updates when performing operations.
- Dark-themed user interface.
- Animated Breadth First Search (BFS) and Depth First Search (DFS).
- Step-by-step traversal highlighting with numbered badges.
- Success and error messages in the log panel.
- Input validation to prevent invalid operations.
- No external libraries or frameworks required.

## Data Structures Implemented

### 1. Linked List
A singly linked list implemented using custom `LLNode` and `LinkedList` classes.

**Operations:**
- Insert: Adds a node at the end of the list.
- Delete Head: Removes the first node.
- Clear: Removes all nodes.

![Linked List](screenshots/linked-list.png)

### 2. Stack
Implemented using a JavaScript array and following the LIFO (Last In, First Out) principle.

**Operations:**
- Push: Adds an element to the top.
- Pop: Removes the top element.
- Clear: Empties the stack.

![Stack](screenshots/stack.png)

### 3. Queue
Implemented using a JavaScript array and following the FIFO (First In, First Out) principle.

**Operations:**
- Enqueue: Adds an element to the rear.
- Dequeue: Removes an element from the front.
- Clear: Empties the queue.

![Queue](screenshots/queue.png)

### 4. Graph
A directed graph implemented using a JavaScript `Map` for storing nodes and an array for storing edges.

**Operations:**
- Add Node
- Add Directed Edge
- Clear Graph

![Graph](screenshots/graph.png)

## Algorithms Implemented

### 1. Breadth First Search (BFS)

BFS explores a graph level by level, visiting neighboring nodes before moving deeper into the graph. It uses a queue internally and a Set to keep track of visited nodes.

![BFS Traversal](screenshots/bfs-traversal.png)

### 2. Depth First Search (DFS)

DFS explores a graph by going as deep as possible along each branch before backtracking. It uses recursion and a Set to track visited nodes.

![DFS Traversal](screenshots/dfs-traversal.png)

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Structure and layout |
| CSS | Styling, dark theme, and animations |
| JavaScript | Data structure logic and visualization |
| VS Code | Development environment |
| Live Server | Local development and browser preview |

## How to Run

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html`.
4. Launch the file using the Live Server extension.
5. The application will open in your default browser.

Alternatively, you can open `index.html` directly in a modern web browser.

## Project Structure

```text
DSA-Visualizer/
│
├── index.html
├── DSA Visualizer Report.docx
├── screenshots/
│   ├── linked-list.png
│   ├── stack.png
│   ├── queue.png
│   ├── graph.png
│   ├── bfs-traversal.png
│   └── dfs-traversal.png
│
└── README.md
```

## Learning Outcomes

This project demonstrates practical implementation and understanding of:

- Singly linked lists and node connections.
- Stack and queue operations.
- Directed graph representation.
- Breadth First Search and Depth First Search.
- JavaScript classes, arrays, Maps, and Sets.
- DOM manipulation and dynamic rendering.
- Interactive web interface development.

## Conclusion

DSA Visualizer provides an interactive way to understand fundamental data structures and graph traversal algorithms. By combining actual JavaScript implementations with real-time visual representations, it bridges the gap between theoretical concepts and practical programming.

---

**Developed using HTML, CSS, and JavaScript.**

*Created as an academic project for learning and demonstrating Data Structures and Algorithms.*

## Disclaimer

This project was developed for educational and learning purposes as part of academic coursework. It is intended to demonstrate fundamental Data Structures and Algorithms concepts through interactive visualizations. It is not intended for commercial use.
