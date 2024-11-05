## GitHub does not allow opening links in new tabs.

# Part 1: SynBioHub Deployment and Setup

### Preparation Downloads:

Download Docker Desktop: \
[Mac](https://docs.docker.com/desktop/install/mac-install/)\
[Windows](https://docs.docker.com/desktop/install/windows-install/)\
[Linux](https://docs.docker.com/desktop/install/linux/) 

Download [git](https://git-scm.com/downloads)

## Deployment

Open Terminal/Command Prompt and Docker
Navigate to where you want to store this. E.g.\
`mkdir iwbdaworkshop`\
`cd iwbdaworkshop`

[SynBioHub2 Docker](https://github.com/SynBioHub/synbiohub2-docker) 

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
These technical details should be kept as the default unless you know you want to change them. 
The Frontend URL is just the URL you’ll use to view.
The Backend URL is the URL to access the API.
The URI Prefix can be described as the location where our data is stored. Most of the time, we want to it to be the same as the frontend URL.

![Some Technical Details](https://github.com/SynBioHub/synbiohub3/blob/main/images/workshop3.png)

### Create First Account
Finally, we ‘ll make our first account. This account will default to admin.

![Create First Account](https://github.com/SynBioHub/synbiohub3/blob/main/images/workshop4.png)

With that, we have set up and deployed SynBioHub.

# Part 2: SynBioHub API

We will use pySBOL2 for this part of the workshop

Open a python environment. \
I will use Anaconda’s Jupyter notebook. Install [Anaconda](https://docs.anaconda.com/anaconda/install/)

Open Jupyter Notebook and navigate to your `iwbdaworkshop` folder.

[Part we'll be using for the demo](https://github.com/SynBioDex/SBOLTestSuite/blob/master/SBOL2/BBa_I0462.xml) \
We need to move the part into the same folder as the Jupyter notebook. 

Open a Jupyter Notebook. 

First, install pySBOL2. `pip install sbol2`

`from sbol2 import *`

There are 4 main parts of using SynBioHub's API - login, submit, search, and download. We will use pySBOL which will be connected to our localhost SynBioHub. Using Python, we can run these commands without needing to go to SynBioHub. Essentially, this will be useful if you would want any of your tools to connect to SynBioHub. 

Steps:
1. Create SBOL Document with the downloaded part.
1. Connect PySBOL to Localhost SynBioHub (note: using something like Google Colab will not allow you to connect to localhost).
1. Login to SynBioHub.
1. Submit the Document.
1. Go back to SynBioHub, Login, and go to Submissions. You can then see the new collection with the added part.
1. Search for the part using the API.
1. Before the download step, we want to first make the collection public. To make the collection public:
    1. Navigate to the Submission page.
    1. Check the box for the collection.
    1. In the header, click Publish. 
    1. In the pop up box, click as new, then Publish. 
1. Create a new PartShop connected directly to the newly formed public collection.
1. Download the part with the API.
1. Go to the file directory to view the downloaded SBOL file. 


Example code: 
![Python Notebook](https://github.com/SynBioHub/synbiohub3/blob/main/images/WorkshopDemoAPI.jpg)

# Part 3: Plugin Development

A lot of people want to develop plugins to personalize their SynBioHub. This section will detail how to develop a plugin using our template.

I will be using Visual Studio Code to edit the plugin, but any Python editor would work. [Download Visual Studio Code](https://code.visualstudio.com/download)

Now, we need to add our plugin code to the same directory as before. Open a new Terminal for this. Navigate to the iwbdaworkshop directory.

Link to Github: [Plugin Template](https://github.com/SynBioHub/Plugin-Visual-Test) \
`git clone https://github.com/SynBioHub/Plugin-Visual-Test.git` \
Open the new folder and open the Plugin code in VSCode: <br> `cd Plugin-Visual-Test` <br> `code -a .` 

For the plugin, there are 3 distinct endpoints: status, evaluate, and run. Status checks if it's currently running. Evaluate does the calculations for the plugin and run returns the result back to SynBioHub.

Steps for creating the plugin: <br>
1. On the evaluate, change the accepted file types to only "Sequence".
1. Open the Dockerfile 

In order for our plugin to be connected to SynBioHub, we need to add its Dockerfile to the same directory as the SynBioHub Dockerfile.
Download it here: [Plugin DockerFile](https://github.com/SynBioHub/synbiohub-docker/blob/master/docker-compose.pluginVisualTest.yml) <br> 
Move the downloaded `.yml` file into the same directory as everything else. 

Now, your iwbdaworkshop directory should look like this:
![directory](https://github.com/SynBioHub/synbiohub3/blob/main/images/workshop7.png)

Once the necessary changes are made to the plugin, we need to build a new docker image of the plugin: <br> 
`cd Plugin-Visual-Test` <br>
`docker build -t synbiohub/plugin-visual-test:snapshot .`

Next, we need to add our new plugin to the docker container of SynBioHub. Navigate to the original Terminal where SynBioHub should still be running. Stop it using `ctrl + c` and the run the new command. <br> 
Inside the directory, you should see the 
`docker compose -f ./synbiohub2-docker/docker-compose.yml -f ./docker-compose.pluginVisualTest.yml up`

Docker should show it running in parallel with the rest of SynBioHub now.
![docker](https://github.com/SynBioHub/synbiohub3/blob/main/images/workshop8.png) 

Go to `http://localhost:8081/status` to make sure the plugin is running. 

Go to the admin page of SynBioHub and go to plugins, enter in a name for the plugin and the url as `http://pluginVisualTest:5000/` into a new entry in the Rendering section.
![rendering](https://github.com/SynBioHub/synbiohub3/blob/main/images/workshop9.png)

Go to submissions and view the page of the part we submitted to view the plugin. 

Take in component, go to sequence,visualize GC content or percent of A, G, C, T
