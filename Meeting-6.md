# Meeting 6 - ALG Group Project Final Meeting

## Final Meeting Notes

We tested Scott's and Joel's algorithms on 20 different mazes, including the original maze, an open-grid maze, simple sanity-check mazes, and trap mazes where the first DFS path is intentionally not the shortest path.

These tests were made to show that we accounted for the weakness Dr. Booth pointed out: the first DFS may find a path to the end, but that path is not always the best path.

## Maze Summaries

**Maze 1:** The original maze used as the baseline test to make sure the updated algorithms still work on the starting project maze.

**Maze 2:** A fully open maze with no internal walls, used as the easiest sanity check.

**Maze 3:** A strong trap maze where the first DFS path is much longer than the actual shortest path.

**Maze 4:** Another trap maze that punishes blindly trusting the first DFS route.

**Maze 5:** A trap maze with a long misleading path, useful for checking whether BFS corrects the DFS result.

**Maze 6:** A medium trap maze where the algorithm must explore more than the first route to find the better path.

**Maze 7:** A maze with a more direct-looking layout that still checks whether both algorithms finish consistently.

**Maze 8:** A trap-style maze where the first DFS path is noticeably worse than the shortest path.

**Maze 9:** A simpler maze used to confirm the algorithms handle easier path layouts without dying.

**Maze 10:** A light trap maze where the first DFS route is only slightly worse than the shortest path.

**Maze 11:** A medium-complexity maze used to test normal maze exploration without being too extreme.

**Maze 12:** A simple sanity-check maze where DFS and shortest path behavior should be close.

**Maze 13:** A mostly straightforward maze used to check consistency on less tricky layouts.

**Maze 14:** A stronger trap maze with loops/shortcuts where full exploration matters.

**Maze 15:** A simple L-shaped path maze with small branches, used as an easy visual test.

**Maze 16:** An open-room style maze with doorway-like passages, used to test navigation through larger open sections.

**Maze 17:** A city/grid-style maze with highway-like paths, used to test repeated intersections.

**Maze 18:** A spiral-ish maze with shortcut paths, used to test whether the algorithm avoids overcommitting to the long route.

**Maze 19:** A snake-row maze, used to test longer forced movement patterns.

**Maze 20:** A sparse random maze with bigger chamber areas, used to test more open and less uniform exploration.

## Mazes to Show During Meeting

We plan to show Maze 1, Maze 2, Maze 3, Maze 12, and Maze 20.

**Maze 1:** Original baseline maze.

**Maze 2:** No-wall sanity check.

**Maze 3:** Best trap maze to show why the first DFS path cannot always be trusted.

**Maze 12:** Simple maze to show consistency.

**Maze 20:** Different-looking maze with more open/random areas.

## Final Run Average Comparison

These averages compare only the third run, which is the final shortest-path run after the maze has already been explored.

**Maze 1:** Scott = 0.2143 sec, Joel = 0.1995 sec. Faster: Joel.

**Maze 2:** Scott = 0.1380 sec, Joel = 0.1373 sec. Faster: Joel.

**Maze 3:** Scott = 0.1374 sec, Joel = 0.1313 sec. Faster: Joel.

**Maze 4:** Scott = 0.1256 sec, Joel = 0.1336 sec. Faster: Scott.

**Maze 5:** Scott = 0.1629 sec, Joel = 0.1340 sec. Faster: Joel.

**Maze 6:** Scott = 0.1341 sec, Joel = 0.1306 sec. Faster: Joel.

**Maze 7:** Scott = 0.1352 sec, Joel = 0.1423 sec. Faster: Scott.

**Maze 8:** Scott = 0.1434 sec, Joel = 0.1354 sec. Faster: Joel.

**Maze 9:** Scott = 0.1276 sec, Joel = 0.1238 sec. Faster: Joel.

**Maze 10:** Scott = 0.1322 sec, Joel = 0.1294 sec. Faster: Joel.

**Maze 11:** Scott = 0.1299 sec, Joel = 0.1411 sec. Faster: Scott.

**Maze 12:** Scott = 0.1350 sec, Joel = 0.1478 sec. Faster: Scott.

**Maze 13:** Scott = 0.1218 sec, Joel = 0.1279 sec. Faster: Scott.

**Maze 14:** Scott = 0.1302 sec, Joel = 0.1354 sec. Faster: Scott.

**Maze 15:** Scott = 0.1278 sec, Joel = 0.1210 sec. Faster: Joel.

**Maze 16:** Scott = 0.1360 sec, Joel = 0.1324 sec. Faster: Joel.

**Maze 17:** Scott = 0.1377 sec, Joel = 0.1374 sec. Faster: Joel.

**Maze 18:** Scott = 0.1504 sec, Joel = 0.1285 sec. Faster: Joel.

**Maze 19:** Scott = 0.2329 sec, Joel = 0.2259 sec. Faster: Joel.

**Maze 20:** Scott = 0.1306 sec, Joel = 0.1351 sec. Faster: Scott.

## Final Run Results

Scott's overall final-run average was **0.1441 seconds**.

Joel's overall final-run average was **0.1415 seconds**.

Scott was faster on **7 out of 20** mazes.

Joel was faster on **13 out of 20** mazes.

## Conclusion

Comparing only the average of the final shortest-path run for each maze, Joel's algorithm was faster on 13 out of 20 mazes, while Scott's algorithm was faster on 7 out of 20 mazes. Overall, Joel also had the lower final-run average at 0.1415 seconds, compared to Scott's 0.1441 seconds.

Because Joel's version performed slightly better overall and passed all 20 maze tests, we decided to use Joel's algorithm as the base for the final `nextMoveTeam4()` function.


[Meeting 6, ALG Group Proj.pdf](https://github.com/user-attachments/files/27466897/Meeting.6.ALG.Group.Proj.pdf)
