# Part 1: SynBioHub Deployment and Setup

### Preparation Downloads:

Download Docker Desktop: \
[Mac](https://docs.docker.com/desktop/install/mac-install/)\
[Windows](https://docs.docker.com/desktop/install/windows-install/)\
[Linux](https://docs.docker.com/desktop/install/linux/) 

Download [git](https://git-scm.com/downloads)

## Deployment

Open Terminal/Command Prompt
Navigate to where you want to store this. E.g.\
`cd work`\
`Mkdir iwbdaworkshop`\
`Cd iwbdaworkshop`

Navigate to [SynBioHub2 Docker](https://github.com/SynBioHub/synbiohub2-docker) 

In Terminal:\
`git clone -b snapshot https://github.com/synbiohub/synbiohub2-docker`\
`docker compose -f ./synbiohub2-docker/docker-compose.yml up`

![SynBioHub Terminal Deployment](https://github.com/SynBioHub/synbiohub3/blob/main/images/workshop1.png)

Your Docker app should also show SynBioHub2 Docker running:

## Setup

Navigate to [http://localhost:3333/](http://localhost:3333/). This is the default URL for SynBioHub2. You should see the setup page.

### Brand your SynBioHub
You don't need to change anything in this section, as you can use defaults. \
Instance Name and Welcome Message: I do like to change these to make sure they're updating correctly. You can always change these later too. \
You can also change the primary color of your SynBioHub

![Brand your SynBioHub](https://github.com/SynBioHub/synbiohub3/blob/main/images/workshop2.png)

### Some Technical Details
Frontend URL is just the URL you’ll use to view. Keep it the same. \
Change the Backend URL to http://localhost:7777/. \
URI Prefix can be described as the location where our data is stored. Most of the time, we want to it to be the same as the frontend URL, which we’ll do here.

![Some Technical Details](https://github.com/SynBioHub/synbiohub3/blob/main/images/workshop3.png)

### Create First Account
Finally, we ‘ll make our first account. This account will default to admin.

![Create First Account](https://github.com/SynBioHub/synbiohub3/blob/main/images/workshop4.png)

With that, we have set up and deployed SynBioHub.

# Part 2: SynBioHub API

We will use pySBOL2 for this part of the workshop

Open a python environment. \
I will use Anaconda’s Jupyter notebook. Install [Anaconda](https://docs.anaconda.com/anaconda/install/)

[Part we'll be using for the demo](https://github.com/SynBioDex/SBOLTestSuite/blob/master/SBOL2/BBa_I0462.xml) \
We need to move the part into the same folder as the Jupyter notebook. 

First, install pySBOL2. `Pip install sbol2`

`From sbol2 import *`

There are 4 main parts of using SynBioHub's API - login, submit, search, and download. We will use pySBOL which will be connected to our localhost SynBioHub. Using Python, we can run these commands without needing to go to SynBioHub. Essentially, this will be useful if you would want any of your tools to connect to SynBioHub. 

Example code: \ 
![Test](https://github.com/SynBioHub/synbiohub3/blob/main/images/WorkshopDemoPt2.pdf)
![Python Notebook](https://github.com/SynBioHub/synbiohub3/blob/main/images/WorkshopDemoPt2.pdf)

Create sbol document 
`doc = Document('BBa_I0462.xml')`

Connect pysbol to localhost SynBioHub (note: using something like Google Colab will not allow you to connect to localhost)
`workshop = PartShop('http://localhost:7777/')`

Login to synbiohub
`workshop.login('dfang97', 'dba')`

Submission of document
`doc.displayId = 'workshop_test'`
`doc.name = 'workshop_test'`
`doc.description = 'submission for the workshop'`
`workshop.submit(doc)`

Go back to SynBioHub, login, and go to submissions.Can see the collection that was just created.

Search:
`parts = workshop.search('BBa_I0462')`
`for part in parts:`
    `print("Part:")`
    `print(part)`
    `print(type(part))`
    `print(part.displayId)`
    `print(part.name)`
    `print(part.description)`
    `print(part.type)`

Download:
doc2 = Document()
`for part in parts:`
    `uriparts = str(part).split('/')`
    `uri = '/'.join(uriparts[3:])  # Join all parts after the base URL`
    `workshop.pull(uri, doc2)`

Some step to download document (can’t find syntax)

# Part 3: Plugin Development

Link to github: https://github.com/SynBioHub/Plugin-Visual-Test
Navigate to same folder as before in Terminal and do git clone
Open in VS code as a template

`docker run --publish 8080:5000 --detach --name python-test-plug synbiohub/plugin-visual-test:snapshot`

Go to docker to see it running

Go to admin page of SynBioHub and go to plugins, enter in url http://localhost:8888/ into the new entry

Go to view page of part we submitted and view the plugin

Add in some code about the plugin to change how it views
