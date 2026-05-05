# Meeting 5

Note: This was an unexpected meeting since we believed that we were done. Unfortunately, none of the other groups' code compiled except ours. Even them our algorithm wasn't finding the true shortest path. So we have to add a bit.

---

## Group Meeting Notes

- Can remove `runNumber` because of the new parameter.
- Need to remove `getLocation()` and `setLocation()`.
- Everyone thinks we do not need to do a redesign.

---

## Current Algorithm Plan

The current plan is:

- **Run 1:** Use DFS to find the end.
- **Run 2:** Use DFS again, but avoid the end.
- **Run 3:** Use BFS to find the better path.
- **Final Run:** Replay the path and get to the end.

Joel has this general idea already.

---

## Main Problem

The problem is that we need to keep track of walls.

Scott already accounted for this.

So all we have to do is add the second DFS to Scott’s code.

---

## Code Changes Needed

- Remove `getLocation()`.
- Remove `setLocation()`.
- Remove `row`.
- Remove `col`.
- Build the matrix while finding the end during DFS Run 1.
- Replace `visited`, since it currently uses `row` and `col`, with something like `graph` and its type.

---

## Roles

### Scott

- Add DFS for Run 2.

### Lucas

- Refactor the code.
- Remove things like `getLocation()`, `row`, `col`, etc.

### Me (Sandro)

- Make a variety of tests where we know the shortest path.
- Compare the results visually.

### Joel and Zain

- Be available for Lucas and Scott if they need help.

---

## My Tasks

- Email Booth about extra libraries.
- Make sure the code actually compiles on his machine.

---

## Next Meeting

**Tomorrow (5/6) at 3:30 PM**  
**Location:** SE Lab

[Meeting 5, ALG Group Proj.pdf](https://github.com/user-attachments/files/27405056/Meeting.5.ALG.Group.Proj.pdf)
