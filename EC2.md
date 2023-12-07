## Connecting to putty
In Host Name(or ip address) go to aws website ec2 instance networking tab to find ip and enter it

Go to ssh->auth->credentials and upload your ppk file

once connected you will be asked for the name in this case its ec2-user

## Install node on ec2 instance
youu must install nvm first by:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash

then . ~/.nvm/nvm.sh
u may need to restart terminal

then install your version for example  nvm install 18.15.0

then nvm use 18.15.0

then do node -v to check version

make sure to install same version as react app had


## Getting backend files to the ec2 instance using github
