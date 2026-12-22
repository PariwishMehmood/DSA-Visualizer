# DSA-Visualizer
Interactive Data Structures and Algorithms Visualizer
# DSA Visualizer

An interactive, web-based application that visually demonstrates fundamental Data Structures and Algorithms using HTML, CSS, and JavaScript.

## 1. Introduction

DSA Visualizer is designed to make learning Data Structures and Algorithms easier by providing real-time visual representations of different data structures and their operations.

The application implements core data structures from scratch using JavaScript and displays their behavior through an interactive visual interface. It also demonstrates graph traversal algorithms through step-by-step animations.

## 2. Objectives

- Implement fundamental data structures using JavaScript.
- Demonstrate how different data structures work internally.
- Visualize operations through an interactive interface.
- Understand graph traversal algorithms through animations.
- Bridge the gap between theoretical concepts and practical implementation.

## 3. Data Structures Implemented

### 3.1 Linked List

A singly linked list implemented using custom `LLNode` and `LinkedList` classes.

**Operations:**
- Insert: Adds a new node at the end of the list.
- Delete Head: Removes the first node.
- Clear: Removes all nodes.

### 3.2 Stack

Implemented using a JavaScript array and following the LIFO (Last In, First Out) principle.

**Operations:**
- Push: Adds an element to the top.
- Pop: Removes the top element.
- Clear: Empties the stack.

### 3.3 Queue

Implemented using a JavaScript array and following the FIFO (First In, First Out) principle.

**Operations:**
- Enqueue: Adds an element to the rear.
- Dequeue: Removes the front element.
- Clear: Empties the queue.

### 3.4 Graph

A directed graph implemented using a JavaScript `Map` for storing nodes and an array for storing edges.

**Operations:**
- Add Node
- Add Directed Edge
- Clear Graph

## 4. Algorithms Implemented

### 4.1 Breadth First Search (BFS)

BFS explores a graph level by level, visiting neighboring nodes before moving deeper into the graph. It uses a queue internally and a Set to keep track of visited nodes.

### 4.2 Depth First Search (DFS)

DFS explores a graph by going as deep as possible along each branch before backtracking. It uses recursion and a Set to track visited nodes.

## 5. Features

- Interactive visualization of fundamental data structures.
- Real-time visual updates after every operation.
- Clean, dark-themed user interface.
- Animated BFS and DFS graph traversal.
- Step-by-step traversal highlighting.
- Numbered badges displaying traversal order.
- Color-coded success and error messages.
- Stack and Queue mode switching.
- Validation to prevent invalid operations and duplicate entries.

## 6. Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Structure and layout |
| CSS | Styling, dark theme, and animations |
| JavaScript | Data structure logic and visualization |
| Visual Studio Code | Development environment |
| Live Server | Local development and browser preview |

## 7. How to Run the Project

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html`.
4. Launch the file using the Live Server extension.
5. The application will open in your default browser.

Alternatively, open `index.html` directly in a modern web browser.

## 8. Learning Outcomes

This project demonstrates practical understanding of:

- Singly linked lists and node connections.
- Stack and queue operations.
- Directed graph representation.
- Breadth First Search and Depth First Search.
- JavaScript classes, arrays, Maps, and Sets.
- DOM manipulation and dynamic rendering.
- Interactive web development.

## 9. Disclaimer

This project was developed for educational and learning purposes as part of academic coursework. It is intended to demonstrate fundamental Data Structures and Algorithms concepts through interactive visualizations and is not intended for commercial use.

## 10. Conclusion

DSA Visualizer provides an interactive way to understand fundamental data structures and graph traversal algorithms. By combining actual JavaScript implementations with real-time visual representations, it bridges the gap between theoretical concepts and practical programming.

---

**Developed using HTML, CSS, and JavaScript.**
