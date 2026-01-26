[01/08/2025] 
- Created this folder for all backend operations of the garden project
- Ordered the pi4 and other components
- Connected the git repository and did some slight bug fixing

[02/08/2025]
- Created a functioning pipeline with app.py and flask webserver host
- Connected the repository to the flask pipeline
- First succesfull POST and GET requests done from the flask server, data 
was randomly created with the fake_weather.py script, which POSTS the data to
the flask server where its stored in a simple python list
- Began learning database basics, have connected a Render hosted database
to the flask repository, but start practicing locally with database scripting
- Created a new folder "PRACTICE" to learn database fundamentals before
adding it to the existing pipeline

[11/08/2025]
- Successfully flashed the raspberrypi 4B, connected to it with SSH from my mac

[12/08/2025]
- Built a map for an entirely different infrastructure:

Most will be done locally on the pi, there will be a local API for communication between the database (also local and offline, a simple sdd connected to the pi) and via cloudfare the git pages static frontend will be able to connect to the local API hosted on the Pi. 

To access the Pi ive setup tailscale on my Mac and pi, this allows me to connect to the pi from wherever I am at all times.

The pi will have internet access with a small 4G internet modem mounted in the shed, to bypass portforwarding restrictions I've setup tailscale for SSH and will use cloudflare for the local API to be accessible for the Git pages. Also to reduce internet usage most communication and datatransfer will be done locally with the local API and local Database. - this setup ensures low internet usage, local hands on storage, global SSH access and 