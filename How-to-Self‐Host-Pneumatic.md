# Quick Start

The current version of Pneumatic is being developed, tested and deployed on Ubuntu/Debian.
We're currently working to offer support for Mac and Windows, but at this point we can't guarantee you won't run into issues on those systems.


1. ## Prerequisites

Git version 2.0 or above
Docker version 2.27 or above
Docker compose version 27.0 or above


2. ## Add the following lines to your hosts file 

On Linux you can use the command:
``` 
sudo gedit /etc/hosts on linux) 
```

127.0.0.1 localhost

127.0.0.1 api-localhost

127.0.0.1 form-localhost

3. ## Clone the repository

git clone https://github.com/pneumaticapp/pneumaticworkflow.git

4. ## Run Pneumatic

in order to run Pneumatic cd into the project's directory and run the command

'''
docker compose up -d
'''

Alternatively, you can run the Pneumatic containers from Docker Desktop.

5. ## Open Pneumatic and register a free account

Once the containers are up and running go to http://localhost in your browser, register a free account and you're good to go.

