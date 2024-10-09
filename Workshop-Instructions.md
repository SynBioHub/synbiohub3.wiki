# Part 1: SynBioHub Deployment

Preparation Downloads:

Download Docker Desktop: 

[Mac](https://docs.docker.com/desktop/install/mac-install/)
[Windows](https://docs.docker.com/desktop/install/windows-install/)
[Linux](https://docs.docker.com/desktop/install/linux/) 

Download git:
https://git-scm.com/downloads 

Open Terminal/Command Prompt
Navigate to where you want to store this
For me: cd work
Mkdir iwbdaworkshop
Cd iwbdaworkshop

Normally, navigate to https://github.com/SynBioHub/synbiohub2-docker 

In Terminal:
git clone -b snapshot https://github.com/synbiohub/synbiohub2-docker
docker-compose -f ./synbiohub2-docker/docker-compose.yml

If you get docker-compose is not a valid command, try “docker compose”. No hyphen
Newer versions of docker removed the old command

Navigate to http://localhost:3333/. This is the default URL for SynBioHub2.You should see the setup page.

Brand your SynBioHub
Choose an instance name. I’ll choose Workshop.
Choose a welcome message. You can just leave the default. I’ll choose “Welcome to IWBDA”
The logo still has a bug, where it doesn’t show appear when selecting one. Still trying to fix.
Can also change the primary color of your SynBioHub
Other things are just checkboxes for those who want some more security or other features.

Some Technical Details
Frontend URL is just the URL you’ll use to view. Should just keep the same.
Backend URL is default http://localhost:7777/. Change it here. 
URI Prefix is sort of like the address where our data is stored. Most of the time, we want to leave it the same as the frontend URL, which we’ll do here.

Finally, we ‘ll make our first account. This account will default to admin.

With that, we have set up and deployed SynBioHub.

Part 2: SynBioHub API

We will use pySBOL2 for this part of the workshop

Open a python environment. 
I will use anaconda’s Jupyter notebook.
https://docs.anaconda.com/anaconda/install/ 

First, install pySBOL2. Pip install sbol2

From sbol2 import *

Link to part we’ll be testing

4 parts of the API - login, submit, search, and download

Create sbol document 
doc = Document('BBa_I0462.xml')

Connect pysbol to localhost SynBioHub (note: using something like Google Colab will not allow you to connect to localhost)
workshop = PartShop('http://localhost:7777/')

Login to synbiohub
workshop.login('dfang97', 'dba')

Submission of document
doc.displayId = 'workshop_test'
doc.name = 'workshop_test'
doc.description = 'submission for the workshop'
workshop.submit(doc)

Go back to SynBioHub, login, and go to submissions.Can see the collection that was just created.

Search:
parts = workshop.search('BBa_I0462')
for part in parts:
    print("Part:")
    print(part)
    print(type(part))
    print(part.displayId)
    print(part.name)
    print(part.description)
    print(part.type)

Download:
doc2 = Document()
for part in parts:
    uriparts = str(part).split('/')
    uri = '/'.join(uriparts[3:])  # Join all parts after the base URL
    workshop.pull(uri, doc2)

Some step to download document (can’t find syntax)

Part 3: Plugin Development

Link to github: https://github.com/SynBioHub/Plugin-Visual-Test
Navigate to same folder as before in Terminal and do git clone
Open in VS code as a template

docker run --publish 8080:5000 --detach --name python-test-plug synbiohub/plugin-visual-test:snapshot

Go to docker to see it running

Go to admin page of SynBioHub and go to plugins, enter in url http://localhost:8888/ into the new entry

Go to view page of part we submitted and view the plugin

Add in some code about the plugin to change how it views


docker run --publish 8080:5000 --detach --name python-test-plug synbiohub/plugin-visual-test:snapshot

Put this on SBH3 wiki
Front page of wiki should be script for first several slides
Separate Ima and Bianca - clear tasks
Get peter on track
SBH2 release
Get zane for paper and workshop

docker run --publish 8080:5000 --detach --name python-test-plug synbiohub/plugin-visual-test:snapshot