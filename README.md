# QuadraSim

A quadtree is a type of tree in which each node has four children. It is a 2D variation of an octree and is most frequently used to divide a 2D space into smaller pieces by dividing a section into four parts.

![Diagram illustrating different types of trees, with examples grouped by category](assets/quadtree-diagram.png)
*This image by unknown author was retrieved from https://opendsa-server.cs.vt.edu/ODSA/Books/CS3/html/_images/PRexamp.png*

<!-- Note: -->
This logic is rather simple, if the quadrant has a node (point) inside it then break it into 4 more quadratns. Rinse and repeat.

<!-- Note: Command to run to compile the program -->
```zsh
g++ -std=c++17 -Wall -Wextra quadtree.cpp -o quadtree
```
