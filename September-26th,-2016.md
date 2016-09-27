## Console 10 Debugging
Today we began debugging Console 10 for problems. This is an image of the entire console.

![](https://s15.postimg.org/ypxtv9fh7/IMG_20160926_113423.jpg)


This is where we encountered the problem: after clicking a certain button, the entire UI would freeze until we refreshed it. It was supposed to prevent player response until one of the objects in the console (a metal plate) stopped spinning, but would still prevent action even after the plate had stopped spinning. This is shown by the loading symbol, preventing any buttons from being pressed.

![](https://s15.postimg.org/8kb66goez/IMG_20160926_113448.jpg)


This shows the debugging log on the tablet where the code is running from; it shows how many errors are occurring during this process, which prevents the player from doing anything.

![](https://s15.postimg.org/kuzjcsl23/IMG_20160926_113415.jpg)


We had an idea that the sensor for testing if the disk has stopped moving was broken. 