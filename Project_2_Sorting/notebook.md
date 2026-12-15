# Project - card sorting

By: Camilla Roinevirta

|Author|Date|What was added|
|------|:----------:|--------|
|Camilla Roinevirta|8.12.2026|Ideation|
|Camilla Roinevirta|9.12.2026|Started notebook|
|Camilla Roinevirta|10.12.2026|Developing idea further|
|Camilla Roinevirta|11.12.2026|Finishing project|
|Camilla Roinevirta|15.12.2026|Finishing notebook|

---

+ **Goal**: Sort playing cards by color
+ **Robot**: Dobot MG400
+ **End-effector**: Vacuum gripper
+ **Programs**: MG400 vision sorting cell

## Initial idea

I wanted to build on top of my last project where I built a solitaire deck with a robot. This time I want to sort the colors into a pile of red and black cards. I will be utilizing a special tray I made last time for the cards to keep them stable and in one place. For my last project, I spent a lot of time struggling with the vacuum, as it wouldn't pick just one card. This time, I will try to implement the improvements straight away.

![Initial idea](attachments/CSPROJECT_INTIALIDEA.jpg)

## Starting to work on with the robot

This time, I decided not to simulation before hand, even though it probably would've been an interesting way of exploring this idea and expand it. I started by setting up the connections and getting used to the interface.

First I wanted to set up the card detection through a camera. I was testing different ways, like recognizing the entire card. This proved to be tricky because the lighting wasn't stable in the lab, which caused shadows to be recognized and set off more pixels than necessary. I changed my approach to only recognize the top left corner to limit the amount of falsely reported pixels. Then I set the thresholds for black and red cards and I was ready with the camera work.

||Red|Green|Blue|
|---|---|---|---|
||Min/Max|Min/Max|Min/Max|
|Red cards:|130/180|10/50|10/170|
|Black cards:|0/40|0/40|0/40|

---

![Camera set up for red and black cards](attachments/REDNBLACK_SETUP.png)

## Developing idea

Once I was finished with the first session working with the robot, I started thinking that I want to make it a little bit more complex than just sorting them into piles. I didn't want to use conveyor belt because I wanted to focus on the project being accessible and some-what realistic. This left me with making the drop off a little different.

I want to bring in the solitaire effect once again. This time, I want to set the cards in a pyramid shape. Having total of 6 card, from top to bottom: 1-2-3. The trick is the alternating color AND a discard pile.

![Pyramid solitaire with a discard pile](attachments/CSPROJECT_PYRAMID_DISCARDPILE.jpg)

The camera recognizes the color, the program decides if the card is going to be set in the pyramid or the discard pile. This is going to repeat until all of the slots are filled.

![Roughly how the project is going to be working](attachments/CSPROJECT_ROUGHOUTLINE.png)

Next, I'm going to work on:

+ Setting approaching, picking up and drop off points
    + Check rotation of robot head
+ Writing out and figuring out the logic string

## 2nd session with the robot

In the first session I had teached all of the approaching and dropping off points so I could get straight to point in this session. According to my plan, I started to work with the logic.

It's main point was to decide if the color was expected - and if it wasn't, to move it to the discard pile. The code should've looked something like this:

```txt
1. While Camera: RED = 0

    2. If Camera: BLACK = 1

        3. [PICKUP AND DISCARD SEQUENCE]

        4. While Camera: BLACK = 1
            5. Wait 0.1
        6. EndWhile

    7. EndIf

    8. Wait 0.1

9. EndWhile

10. [PICKUP SEQUENCE]

11. MoveL APP_SLOT_1
12. MoveL DROP_SLOT_1

13. [RELEASE SEQUENCE]

14. MoveL APP_SLOT_1
```

So, when camera isn't detecting red, it should execute the If-block and once it detects red, it moves the card to slot 1. This, however, turned out difficult to do. The while was not working as expected since this wasn't traditional coding but rather working inside the constraints of the UI.

Biggest issue turned out to be that the interface needed the code to have a while block wrapping the entire code, which didn't work out with my plan.

## Finishing project

After the last session's devastating set backs I decided to re-route. I still wanted to do the pyramid shape with the cards since it added some interesting aspects to the project.

With this in mind, I ended up working with If-logic instead. The code works by recognizing what card is under the camera and then deciding if to put it on the slot. After executing the If-block, if the camera detects the still the same color, the program stops. The code ended up looking something like this:

```text
1. If Camera: RED = 1

    2. [PICKUP AND PLACE SEQUENCE]

    3. If Camera: RED = 1

        4. Stop program

    5. EndIf

6. EndIf
```

Here is a video of the [final project](https://kaltura.hamk.fi/media/t/0_g2jvg6tg).

## Summary

This project had it's ups and downs but I was positively suprised how much I could apply my learning. If I was put to this task at the first lecture, I couldn't have done even 20% of what I completed here.

While I could not execute my project at it's best, that at least leaves space for improvement in future projects. The If-blocks did work and I believe with a little tweaking the discard pile could be added with ease.
