# Intro

Last meeting, we focused on creating one shared data abstraction. Since we could not agree on one implementation during Meeting 2, everyone was asked to come up with an idea for how we should store maze information.

Today’s goal is to choose one shared implementation so everyone can finish coding around the same structure.

---

# Progress Check

We will go around and let everyone explain their personal data abstraction.

# Questions for Everyone

- What data abstraction idea did you come up with?
- What information does it store?
- How would Lucas’s exploration write to it?
- How would Scott’s BFS read from it?
- How would we track current position?
- Does it work for random mazes?
- Is it simple enough to finish before the deadline?

---

# Comparing the Data Abstraction Ideas

Now we need to agree on one idea.

Two important categories I thought of are:

### Simplicity

Is it easy to code and understand?

### Compatibility

Can exploration, BFS, testing, and integration all use it?

---

# My Data Abstraction Idea

```cpp
// current position
// option 1: use actual car location if available
point current = car->getLocation();

// option 2: if we cant use the top then we use this one
static int x = 0;
static int y = 0;

// the rest of my idea is assuming we are using option 1
// if it was option 2, it would be pair<int, int> instead of point
// but again this is rough idea

// visited cells
static set<pair<int, int>> visited;

// known paths/walls
static map<point, vector<bool>> knownOpen;
static map<point, vector<bool>> knownWall;

// dfs exploration
static stack<point> dfsStack;

// finish tracking
static bool foundFinish = false;
static point finishCoord;

// bfs/path replay
static vector<DIRECTION> savedPath;
static int pathIndex = 0;

// run tracking
static int runs = 1;
static point lastPosition;
```

---

## Direction Indexes

| Index | Direction |
|---:|---|
| 0 | NORTH |
| 1 | EAST |
| 2 | SOUTH |
| 3 | WEST |

---

## Movement Rules

| Direction | Coordinate Change |
|---|---|
| NORTH | `y--` |
| SOUTH | `y++` |
| EAST | `x++` |
| WEST | `x--` |

---

## BFS Temporary Tools

This would go in the BFS run itself. It does not have to be global because we do not need it anywhere else.

```cpp
queue<pair<int, int>> bfsQueue;
set<pair<int, int>> bfsVisited;
map<pair<int, int>, pair<int, int>> parent;
map<pair<int, int>, DIRECTION> parentDirection;
```

---

## Meaning of Each Variable

| Variable | Meaning / Use |
|---|---|
| `visited` | Stores every coordinate the racer has physically visited. Lucas uses it in DFS/exploration to avoid repeating already-explored cells. |
| `knownOpen` | Stores which directions from each coordinate are confirmed open. Lucas writes to it during exploration, and Scott reads it during BFS to know which paths can be used. |
| `knownWall` | Stores which directions from each coordinate are confirmed blocked. Lucas writes to it during exploration, and it helps the team tell the difference between “wall” and “unknown.” |
| `dfsStack` | Stores coordinates for DFS/backtracking. Lucas uses it to keep track of where to go back when exploration reaches a dead end. |
| `foundFinish` | Tells us whether the racer has discovered the finish yet. Scott uses it to know when BFS has a real destination to search for. |
| `finishCoord` | Stores the finish coordinate once it is discovered. Scott uses it as the BFS target. |
| `savedPath` | Stores the BFS route as a list of directions. Scott creates it with BFS, and Joel uses it for the final run/path replay. |
| `pathIndex` | Tracks which move of `savedPath` we are currently following. Joel uses it to replay the saved path one move at a time. |
| `runs` | Tracks which attempt we think the racer is on. Integration uses it to decide whether we should explore, run BFS, or replay the saved path. |
| `lastPosition` | Stores the previous coordinate we saw before the current call. Integration uses it to help detect when the racer has been reset for a new run. |
| `bfsQueue` | Stores the coordinates BFS still needs to check. Scott uses it inside the BFS section. |
| `bfsVisited` | Stores the coordinates BFS has already checked. Scott uses it so BFS does not repeat the same coordinate. |
| `parent` | Stores where each BFS coordinate came from. Scott uses it to rebuild the route after BFS reaches the finish. |
| `parentDirection` | Stores which direction was used to reach each BFS coordinate. Scott uses it to turn the BFS route into `savedPath`. |

---

## Map Initialization Reminder

Before using:

```cpp
knownOpen[{x, y}][dir]
knownWall[{x, y}][dir]
```

we need to make sure that coordinate exists in the map and has 4 direction slots.

```cpp
pair<int, int> currentCoord = {x, y};

if (knownOpen.find(currentCoord) == knownOpen.end()) {
    knownOpen[currentCoord] = vector<bool>(4, false);
    knownWall[currentCoord] = vector<bool>(4, false);
}
```

---

# Final Implementation Decision

- Agreed on Lucas’s implementation.
- Doing Joel’s idea instead.

---

# Extra Notes

- Joel proposes that we explore the whole maze instead.
- We split the work up by phases, not by runs.
- This is because we want to get the true shortest path instead of only the relative shortest path.
- The moment we hit the end the first time, the run immediately ends.
- First run: DFS until we accidentally hit the end.
- Second run: use DFS to explore the whole maze, then use BFS to find the shortest path.
- Final run: simply follow the shortest path to the end.

---

# Deadlines

### Saturday by 3 PM

Everyone must push their completed part so I have time to merge and push everything.

### Sunday at 4 PM

Final meeting in the same place for:

- final testing
- cleanup
- submission

---

## Role Updates

| Person | Role |
|---|---|
| Lucas | Working on DFS for both phases: phase 1, finding the end of the maze; phase 2, exploring the rest of the map. |
| Joel + Scott | Working on BFS for the second phase. |
| Zain | Working on the final phase: getting to the end. Also making 3 mock tests so we can run them on Sunday. |
| Me | Final merging and debugging after everyone has pushed. Also available to anyone who needs help. |

---

# Note to Self

Email Booth for the following libraries:

```cpp
#include <stack>
#include <unordered_map>
#include <queue>
#include <set>
```

# Extra Drawings and Images
<img width="527" height="598" alt="image" src="https://github.com/user-attachments/assets/78a8304a-05bf-4fdc-bba3-17d78e86a04e" />

<img width="497" height="237" alt="image" src="https://github.com/user-attachments/assets/1d91b2a3-4d39-4de0-b8f7-1f376973e41a" />

[Meeting 3, ALG Group Proj.pdf](https://github.com/user-attachments/files/27288461/Meeting.3.ALG.Group.Proj.pdf)
