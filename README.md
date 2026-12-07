using { /https://fortnite.com }
using { /Verse.org/Simulation }

crossfade_tracker := class(creative_device):

    # BLANK 1: Make a changeable integer variable named Scrap starting at 0
    var Scrap : int = 0

    # BLANK 2: Make a constant string named ChapterName set to "Chapter 1: The Merge"
    ChapterName : string = "Chapter 1: The Merge"

    OnBegin<override>()<suspends>:void=
        # BLANK 3: Use the keyword that updates a variable to add 5 to Scrap
        set Scrap += 5

        # BLANK 4: Use the command that displays text in quotes on screen
        print("Scrap Collected!")

