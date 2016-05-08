# What Is TimeCounter?
TimeCounter is iPhone app written in swift.
TimerCount is a sports timer that can be used for repetitive exercise.  
It counts down given seconds and sounds alarm when it completes.

In addition to basic count down capability, it also has following features.

1. Allow to specify interval for next repetition.
2. Allow to specify number of raps to repeat.

# How to use

1. Set duration by tupping adjuster button or presets(1m, 2m 1.5m or m)
2. Set interval by tupping adjuster button or presets(5sec, 10sec, 20sec or 30sec)
3. Set raps by tupping adjuster button or presets(1, 2, 3 or 5)
4. Tup Start button to start timer.

When time is up, it triggers an alarm.
After seconds of interval, it sounds alarm again and start new timer.
And repeat it until completing all raps.

![overview](https://github.com/kaizawa/TimeCounter/wiki/overview.png)

# How To Build and Deploy

This repository includes entire Xcode projects.  
After cloning this repository, you can open TimeCount project in Xcode.  
Then, build and deploy to your device.

* Product -> Build
* Product -> Destination -> Your Device Name

You'll see following icon on iPhone Home screen.

![icon](https://github.com/kaizawa/TimeCounter/wiki/icon120.png)