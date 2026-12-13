For the 2026 Advent of Code puzzles, I tried an experiment. I gave GPT the problem descriptions and asked it to solve them in Picat. I ran the programs on my inputs and offered feedback along the way. I didn’t write a single line of the solutions.

What surprised me was how readable the programs were and how naturally GPT moved between different parts of Picat. On Day 7, we tried an event-driven solution using action rules. The program installed rules that watched for ins events, then assigned the known coordinates. Each new binding could wake another rule, and the coordinates eventually propagated to SHOVEL.

Some solutions improved after I tried them on my input. On Day 5, I suggested replacing a parsing helper with a single append/3 call. On Day 9, I suggested reusing Part 1’s deductions to fix as many cells as possible before posting the hcp constraint for the single-loop repair. When breadth-first search was too slow for Day 10, I suggested Picat’s planner. GPT rewrote the search around a sorted list of robot positions and added a lower bound to help the planner prune.

Day 12 showed what GPT could do straight from the problem description. The example’s expanded workshop was nearly ten million tiles on a side. GPT built compact weighted graphs for the rooms and reused them at each level of expansion. The solver found the shortest path without ever building the full map.

I expected GPT to be able to write Picat syntax. I didn’t expect it to move so comfortably between ordinary predicates, SAT constraints, planning, and event-driven action rules. Seeing it put those features to work across a dozen puzzles felt a little supernatural.
