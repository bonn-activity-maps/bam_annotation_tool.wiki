# Accessing the remote Server

> ssh cvg_anno@188.138.127.15 -p 222
>
> Type password: (yourcvgpassword)

# Deploy and Redeploy
First of all, log yourself into the machine as explained above.

Now, you should navigate to the source code folder, which is for now located in `/home/cvg_anno/ThanosDidNothingWrong/src`. 

Datasets are located in `/usr/storage`.


## Updating the source code
If you are redeploying don't forget to pull the latest version of the code from Github.
>git pull
>
>(your Github credentials)

## Redeploying web application

### Managing tmux
Open tmux terminal 'webserver' with
>tmux a -t webserver

tmux is like a normal terminal, but with some more options. To use these options, activate command mode with
`ctrl+B`

Now you won't be able to type into the console, but rather your next input will be associated to a command. In this case, we want to navigate through the other tmux terminals that are open in the background. 

For this, press `S`.

Now we should be seeing a list of terminals called something like "windows" and "windows(attached)" <-- this one is the one we were using. To navigate simply use the arrow keys and select using Enter. 

In case the console appears to be "partitioned" into different terminals, you can switch between them by pressing `ctrl+B` and `arrow keys` to navigate. Intuitively, the direction of the arrow keys is the direction you will move the cursor into the next terminal.

Tmux cheatsheet: https://gist.github.com/henrik/1967800

### Killing the active server
Once we find the terminal with the running server (you should be able to identify it by the output), simply kill it with
`ctrl+C`

### Launching the server
Launch the new version in the tmux terminal
>sh launch_no_docker.sh -aweb

This installs pip requirements, npm packages and launch the new version

Now, you can switch back to other terminal to keep on working, or just close the terminal and tmux will stay open in the background. **DO NOT DO `ctrl+D` to exit tmux** , if you're working with a graphical linux distro (like Ubuntu), which you should, **simply close your local terminal window**.





## Deploying for the first time
Just 
>sh launch_no_docker.sh -aweb

That's it. 

## Redeploying database
Restart database
>sudo service mongod restart

This won't remove the stored data.

## All options
>sh launch_no_docker.sh -h

# Accessing the webpage via Firefox

http://188.138.127.15:82/


# Mongo database backup

Backup the existing data in cvg database in the directory `/home/cvg_anno/database_backups` with the actual date.

Date format: YYYY-MM-DD

> mongodump --host "127.0.0.1:27017" --out /home/cvg_anno/database_backups/$(date +"%Y-%m-%d_%H:%M:%S") --db cvg --forceTableScan

Restore the selected backup (by date). --db option allows to select the name of the database, if it doesn't exist in mongo, it will be created:

>sudo mongorestore --host "127.0.0.1:27017" --db cvg /home/cvg_anno/database_backups/'date'/cvg

## Backups process

**databaseBackups.sh** (in /etc/cron.daily, server. Around 2am)
- Create the backup in /home/cvg_anno/database_backups/'date'
- Merge overlapping actions 
- Remove backups older than 2 days

**removeOldBackups.sh** (in /etc/cron.daily, cvg25. Around 12am)
- Remove backups older than 7 days

**copyBackups.sh** (in /usr/share/cvg, cvg25. Around 3am)
- Copy backups from /home/cvg_anno/database_backups in server to /home/cvg_anno/Data/datasets/actions_in_kitchens/database_backups/ in cvg25 



