## On Main Menu - Zoey Reyes - 2/7/2020
Last week I was able to get standard UI elements to work with the VIVE controller in Unity. As I've begun to flesh out the menus, I've run into the issue that the entire controller is being detected as the interaction point. So it's incredibly easy for you to select another button with the slightest movement accidentally. I'm looking into ways to define further or shrink the player's interaction point to selecting a button substantially easier. Another alternative is that we could switch to a pointer that is essentially a raycast from the end of the controller, this would work; however, the menu would need to change for it to make sense. My current priority is to follow the idea of further defining the player's selection. The colliders are highlighted in the following photo to show how close they are relative to each other.

![](https://i.imgur.com/sKKklvO.png)

## Main Menu Update - Zoey Reyes - 2/14/2020
I've made the menu more vertical and buttons hovering off of the surface of the menu, due to the way the visuals look, it doesn't seem too out of place and feels pretty comfortable. Our QA tester will be coming next week to provide feedback for us. I plan on having them test several iterations of the menu system I've been working on to determine what feels and looks best in the context of our game. I attempted to try an alternative solution similar to that a la 'Keep Talking, and Nobody Explodes' where to get precision, they made the player's contact point extremely minimal. While this would be useful for UI, it does call into question toggling between that selector and the hand, as well as other issues that would need to be solved just for this different tool. For simplicities sake as well as the understanding of the player, this idea was scrapped. I'm going to continue fleshing out the menu functions and designs so they can be tested next week.

## Menu Testing Results - Zoey Reyes - 2/27/2020
Results from the test with Connor:

-Physical Menu feels more novel and cohesive.

-Connor referenced spacing between buttons and elements as the key issue he had when attempting to access UI elements.

-Notes that hovering UI feels overused and out of place for the game's style.

-The interactions and buttons feel responsive, there just needs to be a way to make the selection zone more defined.

With these results in mind, I took to figuring out exactly how to make usability changes while preserving the unique feel of the physically interactive menu. In order to increase the spacing between interactive UI elements, I increased the padding between elements. I also made the colliders for the elements smaller, this seemingly created more leeway in controller placement for each element. So I began to test ways to fix this issue. 

![](https://i.imgur.com/cfXJKww.png)

Out of the solutions I've come up with, I've opted for solution 3, it conserves a significant amount of space but doesn't make the UI elements individually look too small that they are illegible or out of place.