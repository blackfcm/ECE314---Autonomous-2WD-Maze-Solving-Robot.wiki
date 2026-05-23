# Robot Design & Implementation
During development, we experimented with several approaches to improve the robot’s navigation and consistency. Our original design focused on wall following using proportional control to maintain a fixed distance from the wall. While this worked reasonably well for straight movement, the robot struggled with making consistent turns.

To improve performance, we switched to a PID controller for motor correction and straight-line driving. This significantly improved the robot’s ability to drive consistently and made turns more reliable. We also implemented heading tracking as part of the Pledge Algorithm so the robot could avoid getting trapped in loops and make better navigation decisions throughout the maze.

After tuning the robot’s PID gains, encoder counts, and motor speeds, the robot became much more stable and reliable during testing.