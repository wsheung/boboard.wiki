# Welcome to the wormboard wiki!

## Installation for Ubuntu 18.04

### Clone the repo

`git clone https://github.com/wsheung/wormboard.git`

### Install the latest Node** (10.x at the time of this writing)
`cd ~`

`curl -sL https://deb.nodesource.com/setup_10.x -o nodesource_setup.sh`

`sudo bash nodesource_setup.sh`

`sudo apt install nodejs`

**verify its installed**

`nodejs -v`

### If you use **yarn** instead of npm, we need to get yarn installed
`curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -`

`echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list`

`sudo apt update`

`sudo apt install yarn`

**verify its installed**

`yarn --version`

### Time to install dependencies for backend

simply run `yarn` or `npm`

### Install mongodb

add the new key:

`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 4B7C549A058F8B6B`


Add the new repository:

`echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list`

Install Mongodb community edition

`sudo apt update`

`sudo apt install mongodb-org`

**check if mongo is installed**
`mongod --version`

### make sure mongodb can write to /var/log/mongodb/ and /data/db/

`sudo mkdir -p /data/db`

`sudo chmod -R a+wxr /data`

`sudo chown -R $USER:$USER /data`

`sudo chmod -R a+wxr /var/log/mongodb`

`sudo chown -R $USER:$USER /var/log/mongodb`

### start the db using:

`mongod --fork --logpath /var/log/mongodb/mongod.log --port 27017 --logappend`


### Install PM2 (a process manager for Node.js applications)

`npm i pm2 -g` or `yarn global add pm2`

`pm2 start index.js --node-args="-r esm"`

`pm2 startup systemd`

follow the instruction and paste the `sudo env PATH=$PATH:.....` into terminal

`pm2 save`

### You have now created a systemd unit that runs pm2 for your user on boot. This pm2 instance, in turn, runs index.js.

**Start the service with systemctl:**

`sudo systemctl start pm2-yourusername` (your user name default is ubuntu since you're admin)

**Check the status of the systemd unit:**

`systemctl status pm2-yourusername` (your user name default is ubuntu since you're admin)

**Stop an application with this command (specify the PM2 App name or id):**

`pm2 stop app_name_or_id`

**Restart an application:**

`pm2 restart app_name_or_id`

**List the applications currently managed by PM2:**

`pm2 list`

**Get information about a specific application using its App name:**

`pm2 info app_name`

**The PM2 process monitor can be pulled up with the monit subcommand. This displays the application status, CPU, and memory usage:**

`pm2 monit`


## Backend is now setup, you can use `mongo` shell to check if the database is being populated at all, if it isn't working lmk so I can help you debug


## Set up frontend just deploy the app with whatever server you like (nginx, Apache, etc), just remember to change `config.js` in `wormboard/frontend/` to point to the right backend url and port. 

Also make sure your 3001 TCP port is open for incoming so frontend can make the request.










