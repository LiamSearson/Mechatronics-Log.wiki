##Branching Out

Recently, we began working on Consoles 2 and 3, finding and fixing problems within each. Some problems we had were the UI freezing, which we ended up fixing, the "cars" in the console being broken, which we found a colleague to help us fix in order to program it, and the malfunctioning of the motor mechanism in the chaotic pendulum, which is yet to be fixed.

![](https://s13.postimg.org/3t9jziazr/IMG_20161004_105721.jpg)

This is one of the problems we noticed, where if we wanted to open the scene on the UI for the chaotic pendulum, it would freeze and stop all functionality within the UI. (You can notice the button is depressed, yet has not transitioned to the next scene).

![](https://s13.postimg.org/5qavhtr1j/IMG_20161004_105855.jpg)

Looking at the log output on Google Chrome, we found the same issue we had been getting many times before - "cannot read property 'width' of undefined." We eventually fixed this by searching through the code we had written until we found a piece where we had not created an object correctly.

1[](https://s13.postimg.org/rdzts9rfr/IMG_20161004_105901.jpg)

