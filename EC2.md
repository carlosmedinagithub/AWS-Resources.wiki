# Connecting to putty
In Host Name(or ip address) go to aws website ec2 instance networking tab to find ip and enter it

Go to ssh->auth->credentials and upload your ppk file

once connected you will be asked for the name in this case its ec2-user

# Installing Docker on an AWS Ec2 instance
(1) SSH into your instance

(2) Update the Package Database:

```bash
sudo yum update -y
```

(3) Install Docker:
```bash
sudo yum install docker -y
```

(4) Start the Docker Service:
```bash
sudo service docker start
```

# Direct Transfer a Docker Image to EC2 Instance
(1) Save the Docker Image Locally:
```bash
docker save my-image > my-image.tar
```

(2) Transfer the image:
```bash
"C:\path\to\pscp.exe" -i /path/to/your-key.ppk my-image.tar ec2-user@your-instance-public-dns or ip:/home/ec2-user/
```

(3) Load the Docker Image on Your EC2 Instance:
```bash
sudo docker load < my-image.tar
```

# Install node on ec2 instance
you must install nvm first by:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash

then . ~/.nvm/nvm.sh
u may need to restart terminal

then install your version for example  nvm install 18.15.0

then nvm use 18.15.0

then do node -v to check version

make sure to install same version as react app had


# Getting backend files to the ec2 instance using github
insert instructions here


# Running/stopping the server indefinitely
## Making the server run indefinitely
(1) Open a PuTTY session and connect to your EC2 instance.
(2) Install screen (if not already installed)

For Amazon Linux or similar Red Hat-based system, use yum to install screen.
>sudo yum install screen

(3) Start a new screen session

>screen

(4) Run the server
Go to your servers directory, and start your server

>npm run dev

This should start your server as it normally does.

(5) Detach from the screen session
To detach from the screen session and leave your server running in the background, press Ctrl-A followed by D. 

(6) Close PuTTY
You can now safely close PuTTY. Your server will keep running in the background.

## Reconnecting to the server (when needed):
When you want to check on your server or shut it down, log back into your EC2 instance using 
PuTTY, and reattach to the screen session by typing:

>screen -r

If there are multiple screen sessions, you can list them with 
>screen -ls
 
To reattach to a specific screen using its ID use 
>screen -r [session ID].

Stopping the Server:
Once reattached to the screen session, you can stop your server using your usual method (likely Ctrl+C).
