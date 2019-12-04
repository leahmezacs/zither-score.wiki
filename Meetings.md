# [12.02.19] Meeting #8
[What's left?](https://docs.google.com/document/d/11mi4-iU12zHTE_4ingzercD2Qdv4smuS8dEqA9TszNc/edit?usp=sharing)
---
# [11.21.19] Meeting #7
### Priority
1. **Discover and search page (Yu Ting)**
2. **Merge pull request: Syncing to database (Autosave / save to cookie | Validation) (Mengting)** 
3. **Fixing input box position (Jessica/Xiaoyan)**
4. Printing using jsPDF (Leah) : Library / Score (limit to 50 scores ... 8 rows/lines per page) / View

* Integration tests (Leah)

### Components
* SingleScoreInput : for one bar
- 2 maps
* SingleLineScoreInput : for the whole row (4 bars in a row/line)
* ScoreInput : everything else (such as 'Save' and adding a line)

### Tests
* Modal
* Library
* HomePage
* Setting
* NavBar

#### For later...
* Bugs
* User: Admin
* Settings.js
* EditScore.js
  - Removing a line 
* User documentation
* What to remove:
  - Notification button from NavBar
  - Subscription
  - Note: Some features must be removed because of limited open source information
* Change name / status (?)
---
# [11.14.19] Meeting #6
* EditScore.js
  * changing the input
  * hover for + to see symbol
  * `<div>` on top and bottom
  * max of 32 bars (may change if needed to fit page)
    * 4 bars on each row
**This week: Important Tasks**
1. Tests
2. Database, discover, search results
3. EditScore: input (changing entire structure)
4. EditScore: symbols (popup)
---
# [11.07.19] Meeting #5
* EditScore.js
* **GraphQL schema** 
    Note {
        number,
        dot,
        doubleDot,
        line,
        doubleLine,
        curve,
        position
    }
* Time signature: 4/4
* .modal when user clicks 'Create new score'
   - Title
   - Public/Private
* Hidden divs for input (color differentiable?)
* Max of 2 dots above *or* below (cannot be above and below)
* Max of double underlines
* Side nav-bar for Library.js
---
# [10.31.19] Meeting #4
* jsPDF - Client-side JavaScript PDF generator
---
# [10.24.19] Meeting #3
* Revert back to previous commit while the master repo is being fixed
* **amplify**
    * We need to figure out how to get the database set up for everyone
* Score editing wireframe
    * Specifying which buttons to put in this window
    * One scroll bar to scroll through
* Make scores public in library page
* Future plans: collaboration?

* Status meeting #3: Discussing our wireframe in detail
---
# [10.17.19] Meeting #2
* Briefly went over the basics of [numbered music notation](https://en.wikipedia.org/wiki/Numbered_musical_notation)
* Put user stories into issues 
* Extra user stories (as a user...)
    * open text field for each bar
    * create bars
    * limit 8 "notes" (numbers) in each bar
    * save as .pdf to local computer
    * add title of score sheet
    * add author of score sheet
    * Positioning of notes
* **This weekend: Get main function of this app working**
* Login can be done later
* Drawing up wireframe
* Look out for upcoming homework this weekend
* Created a survey to get data.
  * _10.18.19_ Event by Chinese Culture Club in CCNY, interview instructor  
---
# [10.10.19] Meeting #1
1. **Homework 5**
*  We created a google drive folder to host all our homeworks and presentations. Link can be found on Home page.
* Problem 3 - due 
* Problem 1 + 2 - due 
2. We need pages created to contain all zither information. 
3. We switched from campus wire to slack for communication. 
4. Removed guest user from list of users. We now have the following users:
   * Registered/ordinary
   * Subscribed
   * Admin
