# **Tower of Hanoi | CC104 – Data Structures and Algorithms | Course Term Project**

**Overview:**  Tower of Hanoi is an interactive, browser-based puzzle game created in HTML, CSS, and JavaScript to demonstrate the practical use of Stacks (LIFO), move validation, and win-state checking. The player must transfer three disks from Tower A to Tower C using Tower B as an auxiliary tower while following the game's stack rules and trying to finish in as few moves as possible (the minimum/optimal move count for 3 disks is 7 moves). The application runs locally in a browser by opening index.html with no database, backend, game engine, or internet connection required. 

## **Group Members**
1.	Velasco, Edritz Sampol – **Interface Structure**
2.	Soriano, Aleona Fe De Guzman – **Data Structure and Algorithms**
3.	Tamayo, Imee Belle Villanueva – **Visual Design**
4.	Pijera, Lindsay Marie Macaranas – **Gameplay and testing**

## **Gameplay Instructions**
1.	Open index.html in a web browser. 
2.	Click a tower to select it as the source tower (its top disk lifts and the tower is highlighted). 
3.	Click another tower to select it as the destination tower to move the top disk. (Clicking the currently selected tower again cancels the selection.) 
4.	Follow the rules:
o	Only one disk can be moved at a time, and only the top disk of a tower can be moved. 
o	A larger disk can never be placed on top of a smaller disk. 
o	Selecting an empty tower as the source is rejected. 
5.	Win the game by moving all three disks onto Tower C. 
6.	Click Reset Game at any time to reset all towers to their starting state and set the move counter back to 0. 

## **Data Structures Used**

•	**Three Stacks (LIFO – Last-In, First-Out):** Each tower (A, B, and C) is represented as an array inside this.towers within the HanoiGame class (hanoi.js).

•	**Stack Ordering:** The end of each array (stack[stack.length - 1]) acts as the top of the stack.

•	**Initial State:**

o	**A:** [3, 2, 1] (3 is the largest disk at the bottom; 1 is the smallest disk at the top)

o	**B**: [] (empty) 

o	**C:** [] (empty) 


## **Algorithms & Key Functions**
### **Core Game Logic (hanoi.js — HanoiGame Class)**

•	**push(tower, disk):** Adds a disk to the top of this.towers[tower] using Array.prototype.push(). 

•	**pop(tower):** Removes and returns the top disk from this.towers[tower] using Array.prototype.pop(). 

•	**peek(tower):** Inspects and returns the top disk (stack[stack.length - 1]) without removing it, returning undefined if the tower is empty. 

•	**move(from, to):** Validates and executes a single-disk transfer:

1.	Checks that both from and to are valid towers and from !== to. 
2.	Uses peek(from) to verify the source tower is not empty (sourceDisk !== undefined). 
3.	Uses peek(to) to verify the destination is either empty or holds a disk larger than or equal to sourceDisk (targetDisk === undefined || sourceDisk <= targetDisk). 
4.	If valid, pops the disk from from, pushes it onto to, increments this.moves by 1, and returns true; otherwise returns false without changing state or move count.
    
•	**isComplete():** Checks the completion condition by returning true when this.towers.C.length === 3. 

•	**reset():** Resets this.towers to { A: [3, 2, 1], B: [], C: [] } and sets this.moves = 0. 

### **User Interface & Event Handling (game.js)**

•	**Tower Selection & Turn Flow (handleTowerClick(towerKey)):** Tracks selectedTower, highlights the selected tower, blocks moves after completion or from empty towers, calls game.move(source, towerKey), displays error/status messages, updates the move counter, and triggers the victory banner when complete. 

•	**Board & State Rendering (renderStacks(), updateCounter(), updateSelectedHighlight(), showVictory(), hideVictory()):** Synchronizes the DOM disk stacks, move count, tower selection highlight, and victory display with HanoiGame. 

•	**Game Reset (resetGame()):** Calls game.reset(), clears selectedTower, hides the victory banner, re-renders the board, and resets the status prompt. 

## **Launch Instruction**
1.	Obtain the project files (or clone/download the GitHub repository). 
2.	Open index.html directly in a web browser (no server, database, or internet connection is required). 
3.	(Optional) To run the console logic test script in Node.js, open a terminal in the project folder and run node test.js. 

## **Screenshots**

### **Initial Game Screen**


<img width="1366" height="768" alt="Screenshot 2026-12-01 232249" src="https://github.com/user-attachments/assets/16d19592-0005-4b72-9d39-42cd70184c30" />




### **Selected Tower & Valid Move**


<img width="1366" height="768" alt="Screenshot 2026-12-01 232355" src="https://github.com/user-attachments/assets/851a3f53-a2e9-431f-84af-810457fef817" />




### **Invalid Move / Error Guard**


<img width="1366" height="768" alt="Screenshot 2026-12-01 232442" src="https://github.com/user-attachments/assets/774c6651-2b1a-4ee0-91b8-dfc976485a0a" />


<img width="1366" height="768" alt="Screenshot 2026-12-01 232458" src="https://github.com/user-attachments/assets/a2396aa8-7f93-4317-ba2a-dcca72741bd7" />




### **Victory / Completion State**


<img width="1366" height="768" alt="Screenshot 2026-12-01 232618" src="https://github.com/user-attachments/assets/d05db622-d1c8-4c86-895a-7d74bcfd2194" />




