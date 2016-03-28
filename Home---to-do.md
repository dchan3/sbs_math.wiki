sbs_math to do list:


1. Random shutdown? Does anyone else expereince this but every once in a while the app just resets on me.

2. Still haven't figured out the font issue, I'd ignore it for now because we are able to get the font working on iPad/iPhone so that's really most important.

Individual Level to Do's

kCount_01:

1. Implement new graph to expand where we can place the dogs.

2. Clear up memory leak, appears tied to how we create dogs.

kCount_02: 

1. Clean up and add backgrounds like kCount_01

2. Polish the way the dogs line up so that they all line up in the line. (Not sure we have enough room)

kCount_03

1. Clear up memory leak

2. On check, add number counters to dogs during check, 

3. Shonelle: Check out look and see what you'd like to change

4. Make it clearer if their answer is right

5. Issue with put.operator check, if any operator hits another and is below and to the left of put.x,put.y then it goes ahead to check. 

kCount_02_02: 

1. Ensure that the new number counter works.

***


Resolved to do's

1. Memory Leak: When I added the go back to menu button, it seems to have shown we have a memory leak, as we move between scenes it appears the amount of memory we are using goes up. Check out the performance numbers at the center top of the app. It has the fps, then memory.
***

1. The backgrounds look cool! I tried out mixing different colors and backgrounds. What color did you have in mind us using for the text, highlight, balls etc.

The backgrounds are pink, green, and blue so the text would be best as black/yellow with highlights of yellow.
I like how the yellow numbers on the line look with the blue background but I'm not sure how it will look on the green (if ever used on other lessons). _In that case the numbers on the line can stay yellow but the text that spells out the numbers ("one" "two" etc) should be black like the line._

Right now we have the dogs with the yellow outline that turns pink/red when the lesson counts through them on the line. But if we have a different lesson with a pink background we'd have to change that outline. I  have two thoughts that you guys can choose between so you can do what's easiest for you:
_1. Leaving it as is (yellow outline until the lesson is complete then a different color as the lesson counts through the line). Then with the blue background the outline is pink, pink background outline is green, green background outline is blue._
_2. Not having the yellow outline in the beginning when the pets are randomly scattered. The yellow outline only shows when the lesson counts through the pets on the number line. This might look more consistent._

_I don't want to sound picky but these are just some things I noticed that would be nice to touch up if you guys had the time._
_Some ideas:_
_- Thicker vertical lines on the number line, about the same thickness as the horizontal line._
_- Font isn't showing up for me...any idea on how I can fix that or if that is something to fix within the app?_
_(font works for me on mac with iphone sim, but not on pc with android sim. So it's really inconsistent.)_
_- Not sure if this is just because the font isn't showing up on my laptop but when the dogs come back up to the number line, it seems odd to have the numbers that were already on the line half behind the dogs. Can you line up the balls with the numbers and the dogs with the numbers with the numbers on the line so it covers them up on the same spots? Sorry does that make sense? If the balls/dogs cover up the number line numbers the dogs will land on top of the line not on it. But is that okay since even though it's on top of the horizontal line, it's still on top of the vertical line?_

Programming


1. Good work on the menu, not sure how I want to move forward on lesson two it doesn't exactly feel right. For now move onto lesson three the comparison one. 

I will work on the number counter box thing soon but first I put up some ideas for lesson two's animal groupings. 
_I made three bunches with small, medium, and large sized dogs. I kept them in the circle since the balls on the number line are circles, but you guys can play around with what size dogs looks best so they aren't so hard to see._ Originally we thought of having the dogs line up on the number line but that would be too squished together. Instead _I added an image to the github (10s_example.png) and was wondering if we could try something like this? The user drags the bunches of dogs to the line and when the lesson counts through the number line, the dogs line up underneath to show all 10?_

2. Make animal robust and able to take a parameter so that we can specify what type of animal. 


3. Add backgrounds to lesson 1 and change colors to reflect new stuff. 
I noted some things to change under Look above. 


4. Implement tutorial for dragging lesson. - have one where we show it happen then ask the student to try for themselves

I wasn't completely sure which idea you'd end up working with so I added the hand pointer, small chalkboard, and speech bubble. 