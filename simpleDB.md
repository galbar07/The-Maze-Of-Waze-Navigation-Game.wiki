This class gives the user the option to connect the Data Base.<br />It holds 5 class variables:<br />
 * * *  gamesPlayed = will eventually hold number of games the user played<br />
* * * maxUserLevel = will update itself every time the user passes a stage with the required result, to hold the next level that can be played.<br />
* * * bestScores = a one dimension array that will eventually the best scores the user had done, for each of one of the 11 stages.<br />
* * * rankInClass = a two dimensional matrix that will eventually hold the user's rank, comparing to all of the class.<br />
* * * requiredResults = an HashMap that holds the requirements of moves and score for each one of the 11 stages.<br />
**The functions-**

* initHashResult - initializes requiredResults HashMap with the minimum number of score and maximum number of moves.<br />
* printLog - prints to screen the DB in the format:<br />
 * Id: IdNumber, StageNumber, Score, Date
* getKML - returns the KML file from the DB.<br />
* getStats - returns a GUI window with all the statistics of the user: score in each stage and number of game played.<br />
* getRank - returns a GUI window with the user's rank in class for each one of the 11 stages.<br />

