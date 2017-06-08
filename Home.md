# Welcome to the MorganaBot wiki!

MorganaBot is a proxy bot used to connect to the Sahara Laboratory framework. It is written in Python and uses the Flask micro-service framework.

# Before continuing, please ensure the following:
* This program was written in Python 3.5.2. Previous versions are not guaranteed to be compatible.
* Ensure that the Flask package is installed. If it is not, install it using:
> pip install Flask
* A VPN connection to the university is present, it cannot and will not be able to connect to the proper services if VPN is not enabled.

# Walkthrough
* To start the application, open up the command line or terminal and navigate to wherever the directory of the program is.
The file you want is the _bot.py_ file, when you are in the directory where that file is in, you're in the right spot! 

* Run the program by typing _python bot.py_ after initialising, the bot will log into the Sahara Labs framework and return the status code of the request. In addition to this, you should be seeing a message saying _Running on http://0.0.0.0:3037/ (Press CTRL+C to quit)_; note that this only means that it's running on your local machine, so if 0.0.0.0 does not work, try localhost:3037.
![cmdLine](http://i.imgur.com/sulQZym.png)

*Once you launch the program, go to your favourite browser and navigate to the appropriate address, you should be met with the home page. At the moment, we only have one rig available, so click on "1" to proceed.

![homePage](http://imgur.com/kJLQFXq.png)


* Once you've clicked through, you'll be in the results page for the Pendulum Rig. You'll notice that it's an empty table at the moment and there is a status indicator that currently says 'Stopped'. Also, take note of the Play and Pause buttons underneath the status indicator.

![tableStart](http://imgur.com/AUSATz0.png)

* Each and every redirect from the home page redirects to a dormant version of the results page. To start the rig, click on the play button. You'll notice that after a couple of seconds (5), the list will begin to populate and, as time progresses, you'll see the results change after a while as the rig goes through it's automated measurements. Pressing pause will halt the process. Notice that, if you were to visit the Sahara Labs platform on the same browser an instance of the Bot Suite is running, you'll see that as the values of the rig is updated, so to do the rows on the tables. Furthermore, Pausing and Resuming the data generation from the table will also forward those instructions to the rig and pause and resume it.

* The columns of the table, are only limited by the number of JSON variables Sahara Lab returns, for example, should we choose to, we can also add the Watchdog, StepPV, ProcState, StepSP and ProcMode variables as columns to the table. To that end, in order  to keep the code clean, we can also add a date/time variable in the JSON response so that we can parse it and push it through the table also. You can see how these columns were appended within the code as comments.

* The data structure (a python dictionary of dictionaries!) that populates the table is remembered by the server such that if you have two browsers open (they must be different ie. Chrome and Edge will work but two chromes will not), start the rig in one browser, wait for a bit and then start the second browser, by the time the second browser requests the getValue function, it will populate the list to whatever the first browser was up to.

![tableResults](http://imgur.com/ABInHNW.png)

* Also note the text field above the table headings, this field simply filter and parse through the table of results. Do note that if you try and filter the results as the bot and table is running and being populated, the filtered results will 'reset' each time a request to get the results from the rig is made. However, the field itself will not reset so feel free to just hit enter to 'refresh' the search query. The field searches through all columns, the javascript function itself can be viewed in the source code.

![tableFilter](http://imgur.com/00Onh67.png)

# Exiting and Termination **IMPORTANT!**

* When you are done with the MorganaBot, ensure that you follow these instructions carefully. Failure to do so can lead to 'ghost users' appearing and occupying a rig or can result in endless operation of a rig.

1. Pause the scripts

2. Navigate to the hope page

![terminate12](http://imgur.com/A1f09PW.png)

3. Click on Stop Rig. **This process is irreversible** and will log the bot out from the Sahara Account, at the moment, there is no way for the bot to log back in through a button as logging in is done when the application is first launched.

![terminate3](http://imgur.com/Yp4F9G9.png)

4. To verify, navigate to the Sahara Labs address and check whether the bot (using the credentials from the __bot.py__) are still logged in, if not you're good to go!

5. Terminate the program via command line (CTRL+C)


**Bugs**

Though a minor inconvenience at worst, there are bugs that exist with the current prototype.

1. Not really a bug but in simulation, each 'user' was a browser, not an 'actual' separated account on another system. Such that if I had Chrome, Firefox and Edge open, these would all count for separate instances as the connection to the Flask App has cookies bound to each session. Were I to print the cookies of each of these browsers, they would be different.

2. Again, not really a bug but more of a design flaw, the Start/Stop rig functions were a last minute addition for a bug found whereby inelegantly exiting out of the program would cause the rig to keep running unexpectedly. Ideally, the _Stop Rig_ button on the home page should only be accessible by an administrator, as it completely terminates and logs out of the Sahara Labs account. However, since an account system wouldn't be used in the prototype past that functionality, it was omitted in favour of just having it visible to all users for demonstrative purposes.

3. Extending point 2, the Run/Stop scripts on each page conflict with one another and clicking stop on one browser will suspend the refresh of the other browsers. I believe it's caused because every functionality is shared by every user and each function is tied to a request sent to the server. ie. if user A and B are both running the bot and are at the suite page, user A hitting pause will send a request to the server telling it to halt everything even though B may not want to, it's counting the requests made from user A and B to be from the same person -- so to speak. Multithreading or simply rewriting the way how the start/stop functions are done may solve this issue.