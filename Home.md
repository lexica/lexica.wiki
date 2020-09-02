# Proposed Improvements

## Game Modes

Often there are requests to add new features, and these come in the way of additional preferences.
This was wonderful at the beginning of Lexica, when only a few preferences existed, but now it is becoming unmaintainable.
Each new option increases the possible permutations available many tiems over, making it harder to test, but also harder to explain to users what the rules are and how their High Scores are captured.

Going forward, the goal is to design the notion of "Game Modes", whereby we hand-curate a set of preconfigured options using the preferences that are available. Perhaps in the future people could craft their own game modes too.

### Marathon

Unlimited time. Focus on finding as many words as possible at your leisure.

References:
* [New game mode: Find all words](https://github.com/lexica/lexica/issues/160)
* [Feature request: unlimited time](https://github.com/lexica/lexica/issues/93)

### Speed

References:
* [Extra thrill: colorize letters towards the end of the game](https://github.com/lexica/lexica/issues/13)

### Pen and paper

Don't allow the user to select words. Instead just show the words on screen so people can use it as a Boggle board.

References:
* [Randomize letter orientation](https://github.com/lexica/lexica/issues/24)

### Basic

Restrict to only horizontal or vertical words. Perhaps use bigger boards to make it more likely there are good words to choose from.

References:
* [Add setting to only use words in horizontal/Vertical way](https://github.com/lexica/lexica/issues/95)

### Available configuration options

We currently have a bunch of options which could be assembled in various ways to achieve game modes in one way or another. By keeping these in the backend, it allows simpler creation of game modes, and leaves open the notion of users-specified game modes in the future.

* **Hint Mode:** This simplifies gameplay, allowing more words to be found.
* **Time:** The longer time available, the more words can be found. Equally, the less time available, the more pressure you face.
* **Scoring mode:** Scrabble style (more points for uncommon letters) vs original (strictly just the length of word).
* **Letter breakdowns:** Showing the number of words left in each size simplifies the game (though it is broken in the new UI at time of writing).

### Out of scope proposals

While there are many good ideas floating around, some require a few too many changes to the core of Lexica. Implementing these would cause too much rework, and so it is recommended that if these are really desired, that a fork of Lexica is made to support the new formats.

* [Word search](https://github.com/lexica/lexica/issues/110)
* [[FR] new mode: letters in a circle](https://github.com/lexica/lexica/issues/133)