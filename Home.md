This is a scheduled job that's created to allow you to synchronize all of the files in your `Portals/*` folders with the database in DNN.  

# Installation  
Install this extension using the installation wizard in DNN, like any other extension.  

* [VIDEO: How to Install Extensions in DNN](https://www.youtube.com/watch?v=MgLaV0J_eLk)  

# Configuration  
Once installed, you'll need to add the scheduled job and configure it as you desire.  You'll find a video overview of the scheduler below.  

* [VIDEO: How to Use the DNN Scheduler](https://www.youtube.com/watch?v=s6YmO-9VVeg)  

# Features  
Beyond the obvious, this scheduled task will iterate through each site (portal) in a DNN instance and synchronize the file system and database for each site found.  

If any exceptions occur, they will be logged in the `Log4Net` log file, as well as in the DNN Event Log.  

If you turn on the `Log4Net` debugging, you'll see notes added to the `Log4Net` log file so that you know when it starts and ends, which may be helpful in debugging various issues on your DNN website.  

* [VIDEO: Using the Event Log and Log4Net Log Files](https://www.youtube.com/watch?v=uyNebzEy8Bk)  

Finally, there is a symbols installation package included, should you need to debug this extension.  

## Configuration Values  
The following values are suggested when configuring the scheduled job.  

| __Setting__                      | __Value__                                                                      |
|----------------------------------|--------------------------------------------------------------------------------|
| __Friendly Name__                | `Synchronize Portals Folders`                                                  |
| __Full Class Name and Assembly__ | `Upendo.Libraries.FileSync.ScheduledJobs.SyncFiles, Upendo.Libraries.FileSync` |
| __Retain Schedule History__      | `5`                                                                            |
| __Frequency__                    | `1 Day`                                                                        |
| __Retry Time Lapse__             | `1 Hour`                                                                       |  

The only item above that is not optional in how it's configured is the Full Class and Assembly.  That value must match identically.  The remaining values may be updated to match your desired implementation and outcome. 

### Special Notes  
The Friendly Name should very easily identify what the job does without thinking about it.  This way, any superuser can log in and instantly know what it's supposed to do.  

The Retain Schedule History number is really up to you.  How many instances of the task history do you want to be able to look through?  

The Frequency should not be any more frequent than once per day.  Anything more than that could result in a slower-performing website.  

The Retry Time Lapse may be very different from environment to environment, depending on the specifics of the implementation and the environment.  Many variables could be taken into account, including website traffic, up-time expectations, environmental resources, and more.  