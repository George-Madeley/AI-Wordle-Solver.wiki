# Configuration Files

This page documents the reasoning behind each value within the configuration.json files. Change these values at your own risk. If you still do not understand these values, ask me questions about them in the discussions section.

**NOTE:** The default are the values are used for a 4K monitor with default chrome zoom.

| **Name** | **Type** | **Default** | **Description** |
| :--- | :--- | :--- | :--- |
| `pos` (x,y) | `int` | (1676, 711) |This is the x, y position of the top left corner of the top left tile in Wordle. |
| `size` (x,y) | `int` | (495, 599) | This is the width (x) and height (y) of the wordle puzzle. |
| `box` (x,y) | `int` | (20, 20) | The size of the sample box used to get the color of the tile. **NOTE:** This should not include and color from the text or the webpage background. This should only contain the colour from the tile background. |
| `perimeter` (x,y) | `int` | (8, 8) | Some tiles contain a perimeter color, this is the thickness width (x) and height (y) of this perimeter. |
| `colors` -> `grey` (rgb) | `int` | (58, 58, 60) | This is the RGB colour code for the grey background tile. |
| `colors` -> `yllow` (rgb) | `int` | (181, 159, 59) | This is the RGB colour code for the yellow background tile. |
| `colors` -> `green` (rgb) | `int` | (83, 141, 78) | This is the RGB colour code for the green background tile. |
| `colors` -> `black` (rgb) | `int` | (18, 18, 19) | This is the RBG colour code for the yellow background tile. |
| `margin` | `int` | 10 |The tolerance error for the color recognition |
| `share` (x,y) | `int` | (2100, 1350) | The location of the share button. |
| `makeemoji` | `bool` | False | `True` if the AI should generate its own emojis for the record file. `False` if it should copy and paste the emojis generated from the share button.
| `recordfile` | `str` | test/WordleRecord.txt | The file path and name to the record text file relative to the projects directory. |
| `turndelay` | `int` | 5 | The delay in seconds between each turn. Used to0 account for animations. |
| `infiniteloop` | `bool` | False | `True` if the game is never ending like Wordle Unlimited. `False` if the game ends after the first round like Wordle classic. |
| `checkpreviousattempts` | `bool` | True |Asks the user about the previous attempts when `True`. Does not ask the user about previous attempts when `False`. |
| `addwords` | `bool` | False | Asks the user if they would like to add a word at the end of each round when `True`. Does not ask the suer to add a word if `False`. |
