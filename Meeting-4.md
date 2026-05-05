# Meeting 4

Note: in the actual meeting we just agreed to use Scott's implementation. This prep for the meeting wasn't used.

## Intro

Last meeting, we finalized the general direction for the project. We agreed that Lucas’s DFS would be used as the exploration base, and that the next step was to build BFS/path replay on top of that.

The main idea was still:

- **Run 1:** Use DFS to explore and find the end.
- **Run 2:** Use the stored maze information to create a better path with BFS.
- **Run 3:** Replay the shortest/best path.

We also talked about Joel’s idea of trying to explore more of the maze after finding the end, since the first time we hit the end, the run immediately ends. The goal of that idea was to avoid only finding the relative shortest path and hopefully get closer to the true shortest path.

Today’s goal is to test the completed versions, choose the safest final implementation, clean it up, and submit.

---

## Progress Check

First, we need to check where everyone is at.

### Questions for Joel and Scott

- Did you push your most recent version?
- What bugs or issues did you notice?
- Is there anything that still needs to be merged or cleaned?

---

## Zain’s Tests

Check if we can run Zain’s tests for everyone to see and log the times.

---

## Concern With Joel’s Version

Joel’s idea might be better in theory because it tries to explore more of the maze before running BFS.

The problem is that the implementation seems riskier because it uses `car->setLocation()` during BFS.

That means the BFS is not only reading stored maze information. It is artificially moving the actual car object to different points so it can call `car->look()` from those locations.

Reference: [Micromouse](https://en.wikipedia.org/wiki/Micromouse)

---

## Micromouse Rules Notes

The maze is made up of a 16 × 16 grid of cells. Each cell is 18 centimeters square with 5 centimeter-high and 1.2 centimeter-thick walls. The walls are white with red tops, and the floor is black. Mice start at a dead end in one corner, and the goal area is usually a rectangular room in the center of the maze.

The mice are autonomous robots. They must find their way from a predetermined starting position to the center of the maze without help. The mouse has to keep track of where it is, discover walls as it explores, map out the maze, and detect when it reaches the goal.

After reaching the goal, the mouse usually performs extra searches until it finds an optimal route. Once the optimal route has been found, the mouse traverses that route in the shortest possible time.

The mouse cannot exceed 25 centimeters in length or width. Flying, jumping, climbing, and combustion or rocket propulsion are not allowed. The mouse can be disqualified for causing damage to the maze.

---

## Final Cleanup Before Submission

After choosing the final version, we need to clean it before submitting.

- Change the function name to our group name.
- Clean all print statements if there are any.

---

## Note to Self

Must email Booth about the libraries:

```cpp
#include <map>
#include <queue>
#include <vector>
#include <algorithm>
```

[Meeting 4, ALG Group Proj.pdf](https://github.com/user-attachments/files/27404859/Meeting.4.ALG.Group.Proj.pdf)
