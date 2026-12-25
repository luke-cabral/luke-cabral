# Luke Cabral

I’m finishing my M.S. in Computer Science at Case Western Reserve University in May 2027. I’m looking for full-time roles in backend engineering, data engineering or research software. I’m based in Cleveland and open to relocation.

Before graduate school, I taught elementary school for three years and ran a coding club where students built and debugged projects in Scratch and Python.

## Projects

### [Steam review pipeline](https://github.com/acm0212/steam-review-analysis)

I built a Python pipeline that processed **113.9 million Steam reviews** for our team’s analysis. To keep memory use down, it reads 663 Parquet files in batches of up to 32,768 rows. It verifies saved files before resuming an interrupted run.

Of 51.5 million English reviews, 95.43% matched a game. The [merge step](https://github.com/acm0212/steam-review-analysis/blob/main/merge_full.py#L114-L127) flags the rest so we can analyze them separately and checks that the join preserved the row count.

### [Adaptive Deadline Planner](https://github.com/RyanVolkin/adaptive-deadline-planner)

I worked on a four-person team building a scheduling app with Flask and PostgreSQL. I built task management, progress tracking and time estimates. When someone [logs work](https://github.com/RyanVolkin/adaptive-deadline-planner/pull/32), the app saves the time entry and updates the estimate in one transaction.

I also [fixed a navigation bug and added regression tests](https://github.com/RyanVolkin/adaptive-deadline-planner/pull/41) so switching between daily and weekly views keeps the selected date.

### [Thorne](https://github.com/luke-cabral/platformer)

In this Godot platformer, the same stretchable arm can hit an enemy or catch a moving ledge. I wrote the [swing controller](https://github.com/luke-cabral/platformer/blob/master/characters/thorne/swing.gd) in GDScript. It moves the player along a tangent, then corrects the distance to the anchor after each physics step.

[Connect with me on LinkedIn](https://www.linkedin.com/in/luke-c-b3555019b/)
