[Detailed Design](https://github.com/SCCapstone/teamMuseumKiosk/wiki/Design)

1. System has basic GUI of start screen(1.1), initials/email screen(1.2), quiz format screens(1.3), idle screen(1.4), end screen(1.5), admin screen(1.6). Each implemented by JavaFX. 
2. User is required to enter initials and email to start the game. Failure to enter credentials will result in user unable to play the game. This will be implemented using a JavaFX interface and Java for logic. 
3. Client (SC State Museum) can harvest users' emails through the system. Implemented through Java. 
4. User can complete a game in a timely manner. Game will end if user misses a number of questions, rather than playing through every question available. 
5. System can display advertisements uploaded by the client. This will be implemented through JavaFX.
6. Client can preload questions and advertisements into the system.
7. System can run offline at all times or majority of the time. 
8. System can order questions based on difficulty.
9. System can show high scores for the day, week, etc. Implemented with JavaFX
10. System can update high scores accordingly.
11. Application looks good on large monitor. Carefully designed and implemented using JavaFX. 
12. Audio, image, and video capability for questions. Implemented with JavaFX
13. Client can use kiosk for other displays, meaning easy take down of application and start up afterwards.

(DELETE BEFORE DEADLINE): 
Checklist for grading: 
- [x] Create Requirements page
- [x] All features are numbered
- [x] All the major features required by the client are covered in the list.
- [x] The order roughly matches the preferences of the client, or features have been otherwise marked to reflect preferences.
- [ ] Features are described in enough detail so as to be unambiguous.
- [x] All the proof-of-concept issues have been added to Issues and associated with proof-of-concept milestone.
- [ ] Detailed Design images are linked or embedded in the wiki page, and hosted at github.
- [ ] The wiki page is easy to read.