# Method

I created this AI which attempts to solve Wordle problems.

## What Is Wordle?

Wordle, created by Josh Wardle, is a game in which the player has to guess a five-letter word within six attempts. Every time you enter a word, the game tells you which letters, in the previous word, are in the goal word and out of those, which are in the correct position. The game illustrates this information by the means of three colors: Grey, Yellow, and Green respectfully. (See Example Below):

<img src="https://i.guim.co.uk/img/media/abc404c534600f677b795b7c67577ee41290ba58/49_0_1090_654/master/1090.jpg?width=620&quality=45&auto=format&fit=max&dpr=2&s=528586bcd5923959979f35d34eae2102" alt="Wordle Example, By The Guardian" width="250" />

**Figure 1** - Wordle Game example. [1]

From this information, the player must figure out the goal word in the least amount of attempts.

## How the AI was designed

The best AI to use is a knowledge-based AI (the same kind used to beat Mine Sweeper) with logical inference. A knowledge-based AI is an AI that builds up a set of conditions (termed the Knowledge-base) then checks if a certain outcome meets those conditions. In the example of Wordle, the agent (we call the AI an agent) builds up its knowledge base from the results of the previously entered words. If, for instance, we enter the word 'broke' and Wordle tells us that the goal word does not contain the letter 'b', then the agent can add that condition to its knowledge base. If the agent then picks the word 'about', even though it is a valid word, it does not meet the criteria within the knowledge and therefore, is no longer valid. By using these conditions, we can filter out all the words that do not meet the criteria set by the knowledge base.

### Filtering Out Words

To begin, we create a text file containing every five-letter word (or as best as possible). We create an agent class that, upon initialization, reads each word in the text file, verifies that they are valid five-letter words, and then stores them within a list. Next, we build a method that gets a random word from this list. When we enter this random word, we receive the information on whether a letter is in the goal word and if that letter is in the correct position. We then add this to our knowledge then filter out any words from our list that do not meet those conditions. We pull another random word from the linked list of all possible goal words and rinse and repeat.

This proves to be effective however, each time, we are just getting a random word, surely we can do better than that.

### Guess Best Word

If you ever look up Wordle strategies, you will come across people talking about using a 'starting word'. This is a word that consists of the most common letters. But there is a lot of debate about what this word is, therefore, our agent will figure it out.

I built a dictionary where each key is a letter in the alphabet and each value is a list of length five where each element in the list is equal to zero. These lists are used to store the number of times its letter appears in that location in all possible goal words. i.e.

    drank
    about
    trape
    bread

    {"a": [1, 0, 2, 1, 0]}

This way, we can find a starting word with the most common letters in the most common positions.

Once our agent has calculated the number of occurrences of each letter in each position, it then runs through each known word and assigns it a score based on those occurrences. i.e.

    a = [12, 34, 8, 72, 3]
    b = [5, 23, 4, 16, 47]
    o = [6, 4, 23, 6, 34]
    u = [24, 13, 56, 34, 3]
    t = [57, 37, 8, 16, 78]

    about = 12 + 23 + 23 + 34 + 78 = 170

**NOTE:** These are not the actual values.

The word with the best score is the best word to use. I designed the system so that the agent would recalculate each letter's number of occurrences and each word's score after every time the agent enters a word and receives the new conditions. This way, the agent picks the best word for each scenario.

This in theory works very effectively however, there is one problem that I have termed the *-IGHT* problem.

#### The -IGHT problem

First off, what is this problem? This problem occurs when the goal word ends in 'ight'. This is because there are a lot of five-letter words that end in 'ight' ('light', 'tight', 'might', 'night', 'sight', 'fight', 'right', and 'eight'). Because there are more than six words, our agent, in the worst-case scenario, cannot brute force its way to the goal word. Why though?

For example, let's say the goal word was 'eight'. In our current system, if the agent enters 'sight' as the first attempt, the agent builds its knowledge base then filters out any word that does not end in 'ight'. If the agent then enters any of the following words in and order: 'might', 'night', 'light', 'right', and 'fight', the agent will only filter out the word it entered, and eventually the agent will lose (worst-case scenario).

<img src="https://pbs.twimg.com/media/FKaZ40sXMAEl7gE?format=jpg&name=4096x4096" alt="-ight lose example" width="250" />

**Figure 2** - Wordle -ight example. [3]

Now, there is a much more efficient way to go about this problem by using the word 'later'. If after the first guess, the agent entered 'later', Wordle would tell it what letters in 'later' are in the goal word. In this case, it would say that 'l', 'a', 't', and 'r' are not in the goal word but 'e' is, therefore, 'eight' would be the goal word. However, the question is, when would the agent know to pick 'later' and other words in similar situations? (because we can't hardcode this answer into the agent). We do it based on the knowledge each word provides.

### Knowledge Score

Every time the agent enters a word, it learns a number of things. The first time it enters a word, it learns ten things: 'Is this letter in the goal word?' and 'Is this letter in the correct position?' for all five letters. In the -ight example [3] above, every time the player entered in 'might', 'fight', 'right'... they were only learning one thing: "Is this letter in the goal word?" (they would not be learning if that letter is in the correct position as there is only one position remaining). However, if instead, they entered in 'later', they would learn up to nine things.

I could replace the scoring by occurrences system with scoring by knowledge system however, it causes a new problem to efficiency. Using the knowledge method, the agent would use the first five attempts to use every letter possible, then in the final attempt, it would, or would not, guess the goal word.

    abcde
    fghij
    klmno
    pqrst
    uvwxy
    GOAL WORD HERE

Even with this method, there is a chance that the agent will get the right letters but in the incorrect place. So, how can this issue be solved? We need to improve how the agent scores based on knowledge. To do this, the agent needs to infer as much knowledge as possible from the information already known.

Earlier, I stated that 'later' would get a score of nine, however, that is not the case. In example [3], there was only one letter that needed to be known, as a result, the agent already knows the position for that letter. therefore, 'later' would get a score, at most, of five. But this still does not solve our problem. So what else needs to be done?

The agent is a knowledge-based AI and the key part about this type of AI is that it infers information based on what it already knows. In this, it already knows every five-letter word in the English lexicon (ideally). If the agent guesses the word 'enjoy' and Wordle informs it that 'j' is in the goal word, even though we did not use the letter 'x', we know that 'x' would not be in the goal word because there is no five letter word with both 'j' and 'x'. As a result, if the agent were to guess 'beaux' for its second attempt, the letter 'x' would provide zero-knowledge.

So in the -ight example, after the agent guesses sight, the list of possible words would only consist of words ending in -ight. These words are as follows: 'tight', 'might', 'night', 'light', 'fight', 'right', and 'eight'. Each one would get a knowledge score of one. However, because the first letter in the goal word could be 't', 'm', 'n', 'l', 'f', 'r', or 'e', any other letter such 'b' or 'd' would provide zero-knowledge. Therefore, if the agent ranked every word it knew based on its score by knowledge, a word such as later would be placed very high with a score of four (the agent knows 'a' is not one of the possible letters and therefore it does not contribute to that words knowledge score).

These are some examples of how the agent can infer knowledge based on the information it already knows:

- Finds more letters not in goal by scanning through all possible goal words and finding letters, not in any of them.
- Finds more letters in the incorrect position by finding locations where a given letter never appears in all possible words.
- Finds more letters that are in the goal word by scanning through all possible words and finding common letters.
- Finds more letters that are in the goal word in the correct position by scanning through all possible words and finding common letters in common positions.

By using inference, our agent can efficiently determine what word provides the most amount of knowledge.

### Using knowledge and score together

The first word we guess will always provide ten pieces of new knowledge, therefore, it would be better to use the word that contains the letters with the most amount of occurrences.

In addition to this, if the agent ever picks a word that provides zero new knowledge, the agent should then pick a word from the list of possible goal words which contain the letters with the most amount of occurrences.

And finally, it is highly likely that more than one word would have the highest knowledge score, therefore, the agent should pick the word with the highest occurrence score out of those words.

### Double Letters

One major issue with Wordle is double letters. In Wordle, if you guess a word with double letters and the goal word does not contain a double letter, Wordle will tell you if there is only a single letter instead of a double by only coloring in one of the double letters leaving the rest grey [2]. Because of this, most of the algorithms used to infer knowledge and whittle down the list of possible words was amended to suit this fact.

### Image recnognition

The final piece of the puzzle is to get the agent to actually play Wordle. So far, we have only been running tests on my own Wordle version in the command line. To get the agent to play Wordle, we need to give it the ability to enter in words and read the result. First, read the result.

The agent only needs to get the background color of each Wordle tile, it does not need to read any letters as it already knows the previously entered word. To read the colors, the agent utilizes `pyautogui` to take a screenshot of the screen then uses `PIL` to crop the image, divides the image up into 30 separate images, then gets all the colors in said images. Once the agent has got all the colors for a given image, it finds the average RGB values and checks if those values are within a given range for either the color "grey", "yellow", "green", or "black". If they are, the color name is returned.

This all works quite well but everything is hardcoded: the arbitrary range values for each color, Wordle crop size and position, and others. This means that what might work on my computer will not work on someone else. Therefore, config JSON files were created allowing each user to input their unique values and run the agent without any errors relating to reading the data from the screen.

This proved very effective when attempting to get the agent to play Wordle Unlimited, a similar game to Wordle but allows an unlimited number of games to be played each day. 

In terms of entering a word, the agent utilized the `keyboard` module. This module has a built-in function to allow python programs to take control of the user's keyboard and mouse.

### Recording Tests

One final piece was to record each playthrough. To do this, the agent keeps track of all the values it added, removed, or entered then writes them to a text file. Wordle has a share button allowing players to share their progress on their wordle without spoiling the result. Our agent utilizes this button and the `pyperclip` module to copy and paste this progress into the record text file. 

## Testing

The agent was tested using 530 words and only failed eight. Therefore, a success rate of 98.4906%. The agent took on average 4.0434 attempts to solve each word. The words that the agent failed to solve are:

- tally
- laura
- laxly
- gayly
- fatly
- bally
- aloof
- along

Later on, the number of known words was increased from 530 to 9399. A similar test could not be run due to the agent taking an average time of 8 seconds to solve each problem. This would result in a total time of 20.86 hours to test all words. Instead, the agent was put up against Wordle Unlimited to test how effective it was. The results of these tests can be found in `test/WordleUnlimitedRecord.txt`.

## Conclude

To conclude, I developed a knowledge-based AI which utilizes statistics and logical inference to play and beat Wordle problems. The agent will continue to play daily Wordle problems and its results will be recorded. Each day, we will get a more accurate understanding of how effective this AI is at beating Wordle.

## References

[1] <https://www.theguardian.com/games/2022/jan/11/wordle-creator-overwhelmed-by-global-success-of-hit-puzzle>  
[2] <https://www.nationalworld.com/culture/gaming/can-letters-repeat-in-wordle-rules-does-game-have-double-letters-how-to-find-daily-5-letter-words-answer-3557919>  
[3] <https://twitter.com/alc0der/status/1488046655656050691>
