iota implements delta timing and time dilation in an accessible format for GameMaker developers.

The solution chosen for iota is a "fixed timestep" whereby logic is executed at a constant frequency, independent of what the framerate of the game is. This avoids the [nasty mathematics](https://forum.yoyogames.com/index.php?threads/benefits-of-using-deltatime.46495/) of other framerate-correction solutions and should be very familiar to GameMaker developers in general. This is the method featured in [Gaffer On Games'](https://gafferongames.com/) famous ["Fix Your Timestep!"](https://gafferongames.com/post/fix_your_timestep/) blog post, though the implementation has a few minor differences.

Thanks to features introduced in GameMaker Studio 2.3, iota operates on a simple method-execution system. iota also offers automatic variable state resetting and state interpolation to make common code patterns less of a chore to implement.
