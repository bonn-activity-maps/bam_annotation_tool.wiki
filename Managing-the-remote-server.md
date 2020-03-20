# Accessing the remote Server
The server is only accessible from within Informatik's network, hence an account is needed. 
To access the server, the first step will be to connect to the Informatik login network via SSH.

> ssh (youraccount)@login.iai.uni-bonn.de
>
> Type password: (yourpassword)

And we are into the Informatik network. We are now able to, once again, ssh into our remote machine, **cvg25**, with our username.

>ssh (yourcvgaccount)@cvg25
>
> Type password: (yourcvgpassword)

And that's it, we are into the CVG machine our server shall run onto.

# Deploy and Redeploy
First of all, log yourself into the machine as explained above.

Now, you should navigate to the source code folder, which is for now located in `/usr/share/cvg/ThanosDidNothingWrong/src`. Then;

## Updating the source code
If you are redeploying don't forget to pull the latest version of the code from Github.
>git pull
>
>(your Github credentials)

## Redeploying web application
Kill the old container with
>sh launch.sh -saweb

Launch a new container with
>sh launch.sh -daweb

## Deploying for the first time
Just 
>sh launch.sh -daweb

That's it. 

## Redeploying database
Kill the old container with
>sh launch.sh -sdb

Launch a new container with
>sh launch.sh -dldb

This won't remove the stored data.

## All options
>sh launch.sh -h

# Accessing the webpage via Firefox
Now here's where things get interesting, we need to make a _double_ ssh tunnel through your Informatik account from your PC to the CVG machine. There are better ways to do it than the hereby given, but these will do.

## Creating the first tunnel Your PC <--> Informatik
Type in:
>ssh -N -f -L localhost:(localport):localhost:(remoteport) (youraccount)@login.iai.uni-bonn.de

- `localhost:(localport)` is the address you will be accessing from your browser to connect, so make sure that `localport` is different from `remoteport`.
- `remoteport` is the port where the web server is running in the remote machine.

What we do here is redirecting our `localhost:(localport)` address to `localhost:(remoteport)` of the remote machine. Or something like that.


## Creating the second tunnel Informatik <--> CVG
Login to your Informatik account same as before.

> ssh (youraccount)@login.iai.uni-bonn.de
>
> Type password: (yourpassword)

Type in:
>ssh -N -f -L localhost:(remoteport):localhost:(remoteport) (yourcvgaccount)@cvg25

- In this case both `remoteport` are indeed the same value, the port where our server is running in cvg25.

Here we are setting up the traffic redirect from the machine through the Informatik machine and into your pc. Again, something like that.

## Open Firefox
Finally, type in the address bar:
> localhost:(localport)

With the same `localport` you chose before. And magically, the login page should show up on your browser!

If it doesn't, contact me at @dari1495  

# Redeploy using script
>./deploy -tunnel

You should execute it in your pc.

It opens the tunnel between your pc and the login server.
It will ask for your user and password from the informatik account.

When you finish, you should close the tunnel (CTRL+C) 

>./deploy -redeploy

You should execute it in the remote server.

Pull from github, stop the web application and start the new version.

Git will ask for your credentials.

# Mongo database backup

Backup the existing data in cvg database in the directory with the actual date.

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



