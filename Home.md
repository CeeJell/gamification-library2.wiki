# Welcome to the Gamification Library Wiki!

## Every components and its parts: 
**[Achievement](https://github.com/CeeJell/gamification-library2/wiki/Achievement)** <br>
**[AchievementList](https://github.com/CeeJell/gamification-library2/wiki/AchievementList)** <br>
**[FriendList](https://github.com/CeeJell/gamification-library2/wiki/FriendList)** <br>
**[Profile](https://github.com/CeeJell/gamification-library2/wiki/Profile)** <br>
**[ProfilePage](https://github.com/CeeJell/gamification-library2/wiki/ProfilePage)** <br>
**[ProgressBar](https://github.com/CeeJell/gamification-library2/wiki/ProgressBar)** <br>

## How to customize components:
Each Component works as a React-Component, you add it with <_Component_>
The Components have a few Props that you can change, see example of an Achievement below:

<**Achievement** <br>
&emsp;   title={achievement.title}&emsp;  // Value gathered from the variable _achievement_'s child _title_ <br>
&emsp;   description={"This is a description"}&emsp;  // Value in form of a String <br>
&emsp;   picture="https://www.hig.se/images/18.3fe7d2ca18fa413482f1d29b/1716816485390/HiG-eng-original.png"&emsp;  // Link to picture that the achievement will show <br>
&emsp;   percentage={highscore / achievement.goal * 100}&emsp;  // Calculated progress percentage based on highscore and goal value <br> </pre>
_>_</**Achievement**>
<br><br><br>
Each Component is almost fully customizable as each part in the component has a Style-prop to change CSS <br>
**Example:**

<_Achievement_ <br> 
&emsp;   **borderStyle={{borderColor: 'black'}}**&emsp; // Border Color changed to black (note the double curly brackets.) <br>
&emsp;   **progressbarSliderStyle={{accentColor: 'blue'}}**&emsp; // Progress Bar Color changed to blue (note the double curly brackets.) <br>
&emsp;   title={achievement.title}  <br>
&emsp;   description={"This is a description"} <br>
&emsp;   picture="https://www.hig.se/images/18.3fe7d2ca18fa413482f1d29b/1716816485390/HiG-eng-original.png" <br>
&emsp;   percentage={highscore / achievement.goal * 100} <br> </pre>
_>_</_Achievement_>
