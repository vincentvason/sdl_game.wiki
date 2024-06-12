# Enemy's AI & Pathfinding System
AI & Pathfinding System is one of the highlights of this project. Enemies in this game mainly use the A* search algorithm. This part of the code is in the <code>SetEnemyMovement()</code> function (Line 60) in [<code>stage.cpp</code>](https://github.com/vincentvason/sdl_game/blob/main/WitchInTheWoods/WitchInTheWoods/stage.cpp) file. The objective of this function is to set movement for each enemy according to the position of the player and the layout of the stage.

![image](https://github.com/vincentvason/sdl_game/assets/15789782/eb09fb42-5422-4a0b-83e2-ca0d411508df)

## A* Path Search Algorithm

It is a search algorithm that is used to find the shortest path between an initial and a final point. A* is the successor of Dijkstra's Algorithm. Dijkstra's Algorithm takes the priority of searching the same for every depth, neglecting the potential distance from each node to finish. A* utilise the potential distance from each node and add into total weight. This made the A* search algorithm give priority to nodes that are supposed to be better than others and reach the destination and travel through nodes fewer than Dijkstra. The only downside in the A* algorithm is the need to store the estimated distance from the node to the finish point, aside from the distance from the start to the current node.

![image](https://github.com/vincentvason/sdl_game/assets/15789782/5d571794-18ce-49bd-90de-e25ae1f041ab)

*[Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)*

![image](https://github.com/vincentvason/sdl_game/assets/15789782/8a27bc34-1eeb-4976-9060-f87949f019ad)

*[A* search algorithm](https://en.wikipedia.org/wiki/A*_search_algorithm)*

The process of A* search algorithm is as follows:
```
// A* Search Algorithm
1.  Initialize the open list
2.  Initialize the closed list
    put the starting node on the open 
    list (you can leave its f at zero)
3.  while the open list is not empty
    a) find the node with the least f on 
       the open list, call it "q"
    b) pop q off the open list
  
    c) generate q's 8 successors and set their 
       parents to q
   
    d) for each successor
        i) if successor is the goal, stop search
        
        ii) else, compute both g and h for successor
          ii-1) successor.g = q.g + distance between successor and q
          ii-2) successor.h = Estimate distance from goal to 
          successor. (In this project, I used Euclidean Distance.)
          h = sqrt ( (current_cell.x – goal.x)2 + (current_cell.y – goal.y)2 )
          ii-3) successor.f = successor.g + successor.h

        iii) if a node with the same position as 
            successor is in the OPEN list which has a 
           lower f than successor, skip this successor
        iV) if a node with the same position as 
            successor  is in the CLOSED list which has
            a lower f than successor, skip this successor
            otherwise, add  the node to the open list
     end (for loop)
  
    e) push q on the closed list
    end (while loop)
``` 
The related code is in Stage::setEnemyMovement as follows:
```
// 1.   Initialize the open list
// 2.   Initialize the closed list
//      put the starting node on the open 
//      list (you can leave its f at zero)

// Initialize node including: Direction, Current's Location, Parent's Location, g and h (f is computed by f=g+h)
	Cell q;
	q.dir = IDLE;
	q.currentX = egx;
	q.currentY = egy;
	q.parentX = -1;
	q.parentY = -1;
	q.g = 0;
	q.h = getEstimateDistance(egx, egy, pgx, pgy);
	
	vOpenList.push_back(q);
	
// 3.   while the open list is not empty
	do
	{
                //a) find the node with the least f on the open list, call it "q"
		int iw = findTheLeastWeightCell();
                //b) pop q off the open list
		q = vOpenList[iw];
		if(vOpenList.size() > iw) vOpenList.erase(vOpenList.begin() + iw);
                //c) generate q's 4 successors and set their parents to q + compute weight and add the least f
		addQSuccessorToOpenList(tiles, q, pgx, pgy);
                //e) push q on the closed list
		vCloseList.push_back(q);
        //d)  if successor is the goal, stop search.
	} while (q.h > 0);
          
	//After reach goal, trace back from goal to the start node.
	if(vCloseList.size() >= 2)
	{
		for (int i = vCloseList.size() - 2; i >= 0; i--)
		{
			if (vCloseList[i].currentX == q.parentX && vCloseList[i].currentY == q.parentY)
			{
				q = vCloseList[i];
			}
			else
			{
				if (vCloseList.size() > i) vCloseList.erase(vCloseList.begin() + i);
			}
		}
	}
```

## Convert to Enemy Movement
After getting a list of movements, instead of memorising all grid locations. This function reduces the unnecessary point of locations and keeps only a point that needs to change direction.
![image](https://github.com/vincentvason/sdl_game/assets/15789782/09b92466-1add-43f8-a1d4-cc7790d43151)

```
	Facing currentDir = IDLE;
	enemies.vEnemy[ei].clearMovement();
	if (vCloseList.size() >= 2)
	{
                //Add movement to the enemy only when the current direction is not the same as the last one.
		currentDir = vCloseList[1].dir;
		for (int i = 2; i < vCloseList.size() - 1; i++)
		{
			if (vCloseList[i].dir != currentDir)
			{
				int x = STAGE_X_BEGIN + (vCloseList[i].parentX * 32);
				int y = STAGE_Y_BEGIN + (vCloseList[i].parentY * 32);
				enemies.vEnemy[ei].addMovement(currentDir, x, y);
				currentDir = vCloseList[i].dir;
			}
		}

		if ((vCloseList[vCloseList.size() - 2].dir != vCloseList[vCloseList.size() - 1].dir) && (vCloseList[vCloseList.size() - 2].dir != IDLE))
		{
			currentDir = vCloseList[vCloseList.size() - 2].dir;
			int x = STAGE_X_BEGIN + (vCloseList[vCloseList.size() - 1].parentX * 32);
			int y = STAGE_Y_BEGIN + (vCloseList[vCloseList.size() - 1].parentY * 32);
			enemies.vEnemy[ei].addMovement(currentDir, x, y);
		}
	}
	
        //Add movement to player's position.
	if (vCloseList.size() >= 1)
	{
		currentDir = vCloseList[vCloseList.size() - 1].dir;
		int x = STAGE_X_BEGIN + (vCloseList[vCloseList.size() - 1].currentX * 32);
		int y = STAGE_Y_BEGIN + (vCloseList[vCloseList.size() - 1].currentY * 32);
		enemies.vEnemy[ei].addMovement(currentDir, x, y);
	}
 	enemies.vEnemy[ei].updateMoveList();
```






