#Welcome to the AVC-Team-3-2016 wiki!

AVC Report Guidelines: http://ecs.victoria.ac.nz/foswiki/pub/Courses/ENGR101_2016T1/Assignments/AVC.pdf

Report template: https://github.com/kaiwhata/ENGR101-2016/wiki/Report-Writing-guide

Money Spent: $75 (3 anolog IR sensors)

Weekly Progress in a bit more detail:   

###AVC week 1-
We got together as a group for the first time and sorted out our roles. Grace- project leader and helping out with software/hardware. Chris & Michael on software. Aaron and Mayunk of hardware. We were able to half set up the chassis and start the code / finish code for getting the robot to move forward.   

###AVC week 2-
As half of us were away, Michael and Chris were able to work on the code and produce good code for quadrant one and two, we were unable to test it as we were not actually allowed to work in the labs. The chassis was put on hold as the boys were away and unable to finalise this. I was able to update github and see where everyone was up to. We rearranged the robot so it sat higher, leaving space for the battery underneath the pi.    

###AVC week 3-
We were able to test the gate opening and worked but or derivative code did not seem to work and made our robot go off the straight line through the gate. We deleted that part of the code to see if the rest of it seemed to work (will work on derivative) and once we tested that going through the gate, it worked perfectly. The turning of the wheels was quite jolty so we changed that to a slightly lower speed and it stopped the jolt. Quadrants one and two were tested along with the gate opening and we managed to make it through both of those (b- stage). By the end of the lab we managed to have some sort of idea on how to go about quadrant 3, as we now needed a whole new algorithm for this section as we have to deal with t shape white lines, white lines going off to the left, white lines going off to the right and dead ends (no white line). We also realised that we shouldn’t do a full 360 or 90 degree turn to help with these, we needed to just have it turn the wheels until it found the centre of the white line again. For hardware, the boys created a wheel design for the back wheel and then we realised it was not needed and we were to use a plastic ball from a deodorant bottle and attached screws to that and place of the back of the robot. Also for the 3D printing of the chassis we were unable to start on this as we had not yet agreed on a design of the bot. We started off with the idea of the jeep and then decided it might be quite off balance and tilt our robot slightly. So we were also thinking of ideas with the shape of a cylinder so it would be easier to counter balance with the robot. Also the smaller the surface area the easier it is to get through quadrant four with the walls. 
We tried to sort out the derivative of the code as it was not working. Chris was the only one left in the lab as Michael and I had other commitments, he managed to get the robot following the line using the derivative PID system!
*changed speed of robot to 95 instead of 40, it now runs a lot faster.

###AVC Week 4-
This week was quite difficult all round. We found that with having the comp102 test the same day as our lab really seemed to put pressure on the group. The software team managed to tweak out some errors in the code, but are having trouble with implementing the next section. The hardware team have been looking through the CAD design and managed to get measurements and start to work on the design. As we were never taught CAD they were learning from scratch. We managed to agree on the type of IR sensors(analog), and where to place them on the AV. 

###AVC Week 5-
This week was managed to create the wheel component (we brought back using the wheel), and have that connected to the bot. The bot was quite wide, meaning in theory it would be to wide to turn and correct itself in the wall maze. Therefore we made the bot higher rather than wider, to run easier around tight corners. We had a bit of trouble with printing our CAD designs. Therefore couldnt attach them to the bot. The software was needing debugging and we finally got the quadrant 3 code to work. Leaving us with trying to sort out quadrant 4 and putting the sensors on the bot. This is next weeks job.

###AVC Week 6-
This week we managed to attach most of our CAD printing to the bot and have the IR sensors attached ready for the code. The code started off being a little buggy as it was not picking up the right values for the right sensors. Once fixing this problem and adjusting little bits in the code we were able to make the bot work through all 4 quadrants.   

###AVC Week 7-
This week was test week and even though we had already had a pre test that got a 100% we still had to preform again on the day (If we did worse it wouldnt affect our grade). We managed to make it to quadrant 3 on the maze. We were all a bit unsure as to why this occurred. Maybe something to do with the camera angle, lighting or battery life? Also got tested on design: -2/0. With the lowest mark possible of -20/0. Marks taken off for sustainability.   



