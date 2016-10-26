##Branching Out

Recently, we began working on Consoles 2 and 3, finding and fixing problems within each. Some problems we had were the UI freezing, which we ended up fixing, the "cars" in the console being broken, which we found a colleague to help us fix in order to program it, and the malfunctioning of the motor mechanism in the chaotic pendulum, which is yet to be fixed.

![](https://s13.postimg.org/3t9jziazr/IMG_20161004_105721.jpg)

This is one of the problems we noticed, where if we wanted to open the scene on the UI for the chaotic pendulum, it would freeze and stop all functionality within the UI. (You can notice the button is depressed, yet has not transitioned to the next scene).

![](https://s13.postimg.org/5qavhtr1j/IMG_20161004_105855.jpg)

Looking at the log output on Google Chrome, we found the same issue we had been getting many times before - "cannot read property 'width' of undefined." We eventually fixed this by searching through the code we had written until we found a piece where we had not created an object correctly.

![](https://s13.postimg.org/rdzts9rfr/IMG_20161004_105901.jpg)

Fixing the problem - now we are able to transition to the scene we need, and return to open the previous scenes, for example the wave pendulum scene as pictured.

![](https://s13.postimg.org/tsrpcp7on/IMG_20161004_105749.jpg)

Jack Wang's contribution to the project - we found a part of the machine unable to function, and we learned it was scheduled to be removed and repaired. Meanwhile, we had to work around having one less part of a machine while we continued on the rest of it.

![](https://s13.postimg.org/rlivb1d0n/IMG_20161004_105736.jpg)

A closer look, determining the problem:

![](https://s13.postimg.org/f86144nc7/IMG_20161004_105739.jpg)

Later, Jack and I performed tests, manually connecting the motor to a power source for direct control. I turned on the cars to make them go at full speed while he measured the RPM of the cars, which he needed in order to fix the issues with them.

![](https://s22.postimg.org/gfpm5y8cx/IMG_20161025_202611_01.jpg)

A video of the wave pendulum:

[![](https://img.youtube.com/vi/FNRZV96G1Ys/0.jpg)](https://www.youtube.com/watch?v=FNRZV96G1Ys)

A video of testing the 'Pachinko' game on Console 3 after coding it:

[![](https://img.youtube.com/vi/VRt9fAzVQW4/0.jpg)](https://www.youtube.com/watch?v=VRt9fAzVQW4)

A video of Kevin attempting a high score at the Shoot The Moon game on Console 3:

[![](https://img.youtube.com/vi/6p_8OuoJgQ4/0.jpg)](https://www.youtube.com/watch?v=6p_8OuoJgQ4)