## Models:  
![](https://user-images.githubusercontent.com/22942073/47187728-4a513a00-d303-11e8-9931-2ef144415180.png)  
The only data that we want to keep between sessions is questions, ads and users (initials, high score, and email address). All of which have their own files which the application would load from upon start each time. Thus, the data would be stored in memory.

## Views:  

### AdSelection View  
This view is in a popup from the [Admin Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#admin). In this view the user is able to see which advertisements they have in the program and which will be displayed in during the game in the Ad view.  
![adSelection](https://i.imgur.com/mH0HLmI.png)  

### Ad View  
This view is the advertisement space that will on the [Dormant Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#dormant) and [Game Over Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#gameover). Advertisements will cycle automatically like a slideshow based on those selected in the AdSelection view. This is of course only one of the sample advertisements.   
![ad](https://i.imgur.com/uT9rdXZ.png)  

### Admin View  
This view is the entirety of the [Admin Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#admin). It contains all of the options the client will use to update and maintain the app.  
![admin](https://i.imgur.com/OTek9xF.png)  

### Highscore View  
This view is the current highscores of the day,week, and month each rotating through. This view is present on the [Dormant Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#dormant), [Start Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#start), and [Game Over Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#gameover).  
![highscore](https://i.imgur.com/oUOGmJT.png)  

### Information View  
This view is where the information gathering of the app takes place. Users enter their initials and email address before starting the game. This is only on the [Start Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#start).  
![info](https://i.imgur.com/bgp0Brm.png)  

### Login View  
This view is where the client can authenticate to access the Admin Screen, this is in a popup accessed from the [Start Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#start).  
![login](https://i.imgur.com/QpKn44g.png)  

### Question View  
This view is the primary view the app's users will see, where their questions will be displayed and they answer them. This will over course only be on the [Question Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#question). Depending on the type of question, there will be a background picture or relevant picture/video above the answers.  
![question](https://i.imgur.com/5CB4aTE.png)  

### RightWrong View  
This view is in the popup that appears after a user answers a question and will display either that they were correct or wrong. The view originates from the [Question Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#question).  
![rightwrong](https://i.imgur.com/uiqSS1z.png)  

### Score View  
This view displays a user's final score once they have gotten a certain number of questions wrong or answered the max allowed. The text will say "You got the High Score!" when appropriate. This view is in the [Game Over Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#gameover).  
![score](https://i.imgur.com/6Gce7i5.png)  

### Stats View  
This view is what shows the user their current score and strike count during their game. It is present in the top corner of the [Question Screen](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design#question). The red X may be replaced with a shark fin or other museum themed icon.  
![stats](https://i.imgur.com/AWtYa7s.png)  
