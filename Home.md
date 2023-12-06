# Content Authoring Guide

1. Skeleton the threads:
    1. In the [miro board](https://miro.com/app/board/uXjVNZkBuCU=/), create a frame for the thread and label it with the thread number.
    1. Create sticky notes within this frame for each choice that a player is able to make. These represent the fragments.
    1. Ensure that connecting arrows map out the branching choices
    1. Ensure that arrows connect to other threads to communicate where the thread switching happens  
1. Author the thread
    1. Open up the Google spreadsheet. Place the text from sticky notes on the miro board under the notes column to dictate which fragment is equivalent to the skeleton
    1. Create IDs for each fragment (row) in the spreadsheet. 
    1. Enter the GoToChoices as comma-separated fragment IDs in the appropriate column. 
    1. Write content in the “content” column
    1. Write the choice label in the correct column
    1. Ensure that the pre/post conditions are correct
1. Render the thread text into Step code using the utility script in `StoryAssemblerRedux/Utilities/frag_creator/`. This will copy the Step episode into the Unity project. 
1. Playtest the game in Unity 
1. Take of narrative discontinuities 
1. Play other writers' threads as well 
1. Revise, rewrite, edit, repeat