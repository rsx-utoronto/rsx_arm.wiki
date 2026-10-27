# The "I wish I knew that earlier page"

If you've been on a wild goose chase trying to fix a bug and the solution ended up being really simple, just put some tips here which future members may/may not look at (or can at least pass to Claude). Anyone can/should edit this!

* **NEVER** use classic `print()` statements with ROS2 nodes! If you do, write them along the lines of `print("Hi", flush=True)` as ROS2 keeps these buffered, and it may look like execution of some parts of code are inexplicably delayed. 