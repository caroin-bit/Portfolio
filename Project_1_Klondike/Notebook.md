# Project - Solitaire

|Author|Date|What was added|
|------|:----------:|--------|
|Camilla Roinevirta|7.10.|Ideas|
|Camilla Roinevirta|12.10|Started notebook|
|Camilla Roinevirta|13.10|Worked on stability|
|Camilla Roinevirta|14.10|Formatting notebook|
|Camilla Roinevirta|15.10|Simulation work|
|Camilla Roinevirta|16.10|Getting simulator more accurate|
|Camilla Roinevirta|18.10|Working with 15 card simulation|

---

+ **Goal**: Build a simple 5 x 5 klondike solitaire deck
+ **Robot**: Dobot MG400
+ **End-effector**: Vacuum gripper
+ **Programs**: RoboDK, DobotStudio Pro

## Initial idea

When the project got announced, my thoughts immediately went to my mom. She suffers from arthiritis on her hands, so nimble tasks are not easy anymore. One of the reasons for my decisicion to try to get into robotics was to help people like my mom with things they can't enjoy anymore.

So, I got to thinking. My mom's mobility is still good so a lot of the pre-given ideas are still doable. But one thing that she can't do anymore is play solitaire (which she loves). She can handle single cards and play the actual game but doing the set up is very tiring for her fingers. For this project I won't be getting into flipping the cards but making a simple set up with cards facing up. The shuffling will still be done by a human but stacking the cards in a simple Klondike form will be done by a robot with a vacuum end-effector.

![Inspiration by Solitaire Bliss](https://cdn.solitairebliss.com/content-uploads/Classic%20Solitaire.webp)

## Establishing goals

I have a few goals for this project:

+ Robot succesfully picks up cards from a pile in succession
+ Robot places cards in five rows, starting from the right
+ Cards will be placed partly on top of each other

## Manual operation

Before I get into the simulation, I need to have reference point. Mostly to see what the process will look like - partly to compare times.

The general setup will look something like this:
![General setup](Images/picking_and_routes_ex.jpg)

Here green lines represent bringing in the cards from the stockpile. The orange lines represent the robot returning to the stock pile for a new pick up. This cycle will be repeated 15 times to place all cards.

> ***NOTE***: I will still be experimenting with the placement of the pick up point. Final result will depend on the space available.

The cards will be placed in order from right to left, top to bottom row at a time like shown in this picture:
![Placement of the cards](Images/placement_of_cards.jpg)

### Manual operation times

|Average time|48.12 s|
|---------|:---:|
|First try|54.14 s|
|Second try|42.81 s|
|Third try|44.42 s|

### Notes

While doing the manual process for this solitaire, I noticed that when I pick up a card, few of the top cards tend to move around. This raises a few questions:

1. Will the vacuum gripper be gentle enough to lift the top card without disturbing the pile?
2. Could this be eliminated with a tray where the pick up pile will be placed?
3. How much does placing a card in the solitaire deck disturb the other cards?

I believe addressing question 2. will show the biggest difference since it could also eliminate the issue raised by question 1. I will also try to address question 3. by placing **a mouse pad** or **a cardboard sheet** underneath the deck to give the cards more stability.

[12.10.2026]

## Tackling stability issues

I wanted to clear any hesitations I had come up earlier and wanted to make something to hold the cards at the pick up point. I did not want this to be a problem during testing where I could not fix it immediately.

I wanted the tray to be snug around the cards so any extra movement would be eliminated. It still should not be too tight so that the robot can work effortlessly with them. I ended up making two different versions:

**Version 1:**
![Tray for cards, version 1](Images/cardholder_v1.jpg)
This first version is very simple box that I cut to the shape I wanted. Then I taped all of the corners so it holds it's shape. The top cards can move a little bit but the bottom stayed a little too tight. It could still be utilised since for this project I won't be using the entire deck.

**Version 2:**
![Tray for cards, version 2](Images/cardholder_v2.jpg)
I made this second version in case the first one proved too tight. This version has more space around the edges and it could be clamped to the table for extra stability. This version is also more flexible and it has a tad bit more space for the cards.

[13.10.2026]

# Simulation

## Starting to work on simulation

After I established my goals and had cleared some hesitations, I started to work on the simulation. I imported *solution_digital_input_HAMK_Vacuum_gripper_MG400.rdk* and *Card1.stl* (provided by teacher) and used it as a starting place for my simulation. I deleted everything I didn't need so I could start from the beginning.

I started by setting all of the cards on top of each other. 

![Stack of Cards](Images/card_stack.jpg)

I decided to start working with only five cards since I was using the card model used for postcard assembly. I proceeded to set pick up targets for each cards and started thinking where to place them.

I was struggling a little bit with managing the vacuum gripper once I started working with the first card. Things started to go a little bit more smootly once I set a reset point. It would not let me set a reset point for only the card so I ended up doing *Set joints home* -event and resetting the card back to the stack.

![First card placement](Images/first_card_placing.jpg)

After finding a spot for the first card I started working on actually picking it up and placing it down. I used the programs already set in the model to make my own. I did notice that to pick the card straight and putting it down straight needed me to do some tweaking with the vacuum gripper but it ended up working out. Though you can see in the picture that the reference frames are wonky. I will be tackling this later on.

![Setting targets for three cards](Images/targets_three_cards.jpg)

Placing the first card lets me get targets for each card. For each I used two: Approaching point and drop off point. Here things started to move forward a bit faster and next up was setting the cards on the next row.

![Four cards' placements](Images/four_card_setup.jpg)

I decided to do a inverted solitaire set up (amount of card decreasing per column going left to right). Mostly I did it this way so I didn't have to move all previously pinned targets.

![Final five card setup](Images/finished_five_card_setup.jpg)

Finally, after about three hours of learning and working, I finished the first five card setup. Simulation works well, the robot picks up the cards, places them correctly and returns to starting point. First success with simulation! Next I wanted to tweak the targets, add cards and see how that would go.

## Continuing with simulation

I made a new station, while keeping the previous set up. I wanted to move the stack to  the side so I'd have more space working with the set up. This part went pretty smoothly. I was just fixing the targets to be a little bit more aligned so they would be easier to conceptualize.

![Different setup with five cards](Images/different_setup_five_card.jpg)

In the picture you can see I placed the new deck in front of the robot so the movement limit wouldn't be a problem. I had to tweak the targets a little bit so the cards would align better with each other.

![Adding sixth card](Images/six%20card%20setup.jpg)

I didn't want to change the stack so I decided to add the sixth card to a different stack. Here the third card I had to add closer to the fourth card because I was reaching the max reach.

[Here](https://kaltura.hamk.fi/media/RoboDK%20six%20card%20solitaire/0_z34icsbb) you can see a video of the six card simulation.

[15.10.2026]

## Developing simulation further

I started my second day of simulation work by finding a size accurate playing card. I settled on a card made by 529Designs via [Maker World](https://makerworld.com/en/models/521125-ace-of-spades-playing-card-true-to-size?from=search#profileId-446915). Then I deleted the previous cards and placed 10 playing cards in a stack.

![Stack of playing cards](Images/playing_card_stack.jpg)

I placed the cards 1.7 mm apart from each other and then proceeded to place the pick up targets for them. This was easier since I've already done it a couple of times.

![Resetting targets](Images/targets_10_cards.jpg)

Setting the targets for the cards is pretty repeatitve but it gets faster the more one does it. I decided to start with five cards on the first row since I will be adding the last 5 once I know the 10 card setup works.

[16.10.2026]

## 15 card solitaire in RoboDK

I worked on the 15 card solitaire once I had finished it with [ten cards](https://kaltura.hamk.fi/media/10%20card%20solitaire/0_aids7jyy). I had a persisting issue with the 6th card where it would not get picked up when the simulation tried to execute it from a main program but by running it "by itself", it worked. I could not figure out what was wrong with it since nothing seemed amiss. In the end I just ended up executing it by itself.

Finally I added the last five cards. I added the 5 cards to a different pile for easier set up.

![Two stacks for 15 cards](Images/15_cards_stacks.jpg)

Everything went pretty smoothly until I got to the fourth row. The robot could not reach far enough so I ended up moving the other targets by 40 mm to make it work better. This happened again at 5th row because I had completely forgotten I even had a fifth line coming up. In the end I just placed the 15th card at the very limit of the robots X-axis.

![Finished simulation](Images/finished_15_cards.jpg)

In general I am very pleased with how the simulation worked and I'm even more excited to work it out with a real robot. [Here](https://kaltura.hamk.fi/media/15_card_solitaire.mp4/0_os59m0h1) is a video of the finished simulation.

[18.10.2026]

# Robot work

## First day of testing

I started working on the first day by recording the pick up and drop of points in DobotStudio Pro. I had learned from the simulation, that it's best to record approaching and dropping points seperately so the robot doesnt hit anything in it's path. I also drew the card locations on paper so if something got knocked over, it wouldn't ruin everything I was working with.

Pretty soon I realized the first problem: the vacuum was too strong. It would pick up multiple cards at a time which is obviously not the best case scenario. 

![Robot picking up multiple cards at a time](Images/multiple_cards_fail.jpg)

I also could not set the rotation of the vacuum head to make the cards form a straight line. I tried to patch this issue by setting the pick-up pile in a way that the cards would be straight without messing with the vacuum head. The result at the end of the day really left me scratching my head.

![Wonky cards](Images/non_rotated_cards.jpg)

So, I had at least two problems:
1. Multiple cards were getting picked up at a time – possibly a material issue as the cards were relatively old
2. Rotation was not getting recorded in the DobotStudio.

[19.10.2026]

## Second day of testing and demo

My goals collapsing and my failures present, I wasn't exactly hopeful walking in the lab on the second day. I had decided that I will attempt setting the cards in more of a semicircle position and decreasing the amount of cards from 15 to 6 (for time's sake).

### Testing

Once I started setting up my new plans, I realized I could set the rotation if I used the control panel in DobotStudio instead of doing the rotation of the end-effector by hand. This reveresed the plans back to the original but I still ended up keeping the six card deck.

The testing was a lot of trial and error: the picking up multiple cards was still happening. I used a different robot which was able to create a vacuum seal on the card. I ended up just turning the vacuum on and off after a second wait and then move the cards to it's spot, then using pressure setting to remove the created vacuum seal.

After tuning it, I wanted to try the first edition of my stack box which turned out to work better because it would "scrape off" the extra cards before lifting a card out completely. I changed the pickup point for the cards to the corner of the cards instead of the middle. Finally, adding and increasing wait times between actions, eliminated my problem effectively. All changes ended up transforming my cycle from:

![Two cycles written by hand](Images/original_cycle.jpg)

to:

![One cycle in Blockly](Images/onecycle.jpg)

So I fixed my biggest issue by:
+ using a different robot
+ picking the card from its corner
+ changing the stack's box
+ adding wait time

I also wanted to record the times it took the robot to execute the six card deck. It's not comparable to the original manual operation times since that was done for 15 card deck but here they are in any case:

|Average time|48.12 s|
|---------|:---:|
|First try|57.34|
|Second try|57.16 s|
|Third try|56.45 s|

### Demo

After testing the cycle approximately one thousand times to be sure it ran smoothly, I was ready to present it as a demo. I underlined the hardships I faced, the decisions and the reasons behind it. 

You can find a video of the working six card solitaire deck [here](https://kaltura.hamk.fi/media/t/0_yz79ut0r)

[20.10.2026]