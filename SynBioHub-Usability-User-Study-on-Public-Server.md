# SynBioHub Installation

## Prerequisites

Open a command prompt/terminal. Opening the terminal depends on your operating system: on Windows, press 

```
Win + R
and search wt or cmd
```

on macOS, press 

```
Cmd + Space
```
and search for "Terminal" 

and on Linux, press 

```
Ctrl + Alt + T
```

Check whether Docker is installed. Type the following into the terminal.

```bash
docker --version
```

If not, download Docker Desktop:

  - Mac: https://docs.docker.com/desktop/install/mac-install/
  - Windows: https://docs.docker.com/desktop/install/windows-install/
  - Linux: https://docs.docker.com/desktop/install/linux/

After downloading Docker Desktop, open the application.

Check whether Git is installed:

```bash
git -v
```

If Git is not installed, download it from:

https://git-scm.com/downloads

Check whether node is installed:

```bash
node -v
```

If node is not installed, download it from:

https://nodejs.org/en/download

---

## Create Workshop Directory

In a Terminal / Command Prompt, navigate to your working folder and create a new folder for this user study:

```bash
cd "your folder name"
mkdir SynBioHubWorkshop
cd SynBioHubWorkshop
```

---

## Clone and Start SynBioHub

You should now be in the SynBioHubWorkshop folder. Run the following commands:

```bash
git clone -b snapshot https://github.com/synbiohub/synbiohub2-docker

docker compose -f ./synbiohub2-docker/docker-compose.yml up
```

![userstudy1](https://github.com/SynBioHub/synbiohub3/blob/main/images/UserStudy1.png)

You should see the SynBioHub Docker process running inside Docker Desktop.

![userstudy2](https://github.com/SynBioHub/synbiohub3/blob/main/images/UserStudy2.png)

---

## Initial Setup

Open a browser and go to:

```text
http://localhost:3333
```

You should see the setup page.

### Part 1 — Instance Information

Enter:

**Instance Name**

```text
SynBioHub Workshop
```

Other settings such as color can be customized optionally.

![userstudy3](https://github.com/SynBioHub/synbiohub3/blob/main/images/UserStudy3.png)

---

### Part 2 — Technical Details

1. Click **Show Advanced Options**
2. Click ok to Enable advanced options
3. Change URI Prefix to:

```text
https://synbiohub.org
```

This enables data uploads.

![userstudy4](https://github.com/SynBioHub/synbiohub3/blob/main/images/UserStudy4.png)

---

### Part 3 — Admin Account

Fill in all required fields to create the initial administrator account.

![userstudy5](https://github.com/SynBioHub/synbiohub3/blob/main/images/UserStudy5.png)

Click:

**Create My SynBioHub**

---

## Upload Data

1. Download the [zip file](https://github.com/SynBioHub/synbiohub3/blob/main/images/igem_parts.zip). 
1. Unzip the file inside your workshop folder
1. Open a new terminal. 
1. Execute the commands below:

```bash
cd "your folder name"
cd SynBioHubWorkshop/igem_parts
node upload.js
```

You may get an error that says "cannot find module 'request'". Run:

```
npm install request
```

If you have other errors, please install those packages as well. If you continue to experience errors, please let someone know. 

You should see output showing files being read and uploaded into SynBioHub.

![userstudy6](https://github.com/SynBioHub/synbiohub3/blob/main/images/UserStudy6.png)

---

## Verify Upload

After upload completes:

1. Go to the SynBioHub home page at http://localhost:3333. 
2. Click **Search Designs**

You should now see the uploaded data.

---

# Task 0: Study Instructions

Thank you for your interest in participating in this study. Please follow the steps below:

## Step 1: Get your Participant ID from an administrator. 
If you are doing this user study asynchronously, please email me (daniel.fang@colorado.edu) to receive your participant ID.

## Step 2: Complete the Screening Form
Begin by completing the screening questionnaire to determine your eligibility for the study. Use ctrl+click on the link to open in a new tab. 
<a href="https://forms.gle/cTfQNaL7pYNb72eu7" target="_blank" rel="noopener noreferrer">Screening Form</a>

## Step 3: Review and Sign the Consent Form
If you meet the eligibility requirements, the researcher will provide you with a paper copy of the informed consent form. Please read the form carefully and sign it if you agree to participate.

## Step 4: Complete the Starter Questions
After signing the consent form, complete the starter questions. Use ctrl+click on the link to open in a new tab. [Starter Questions](https://forms.gle/q23ByytbadjNA4Rz6) 

## Step 5: Begin the Study
Once you have completed the starter questions, you may proceed to the study tasks.

Thank you for your participation.

# Introduction for Participants for the Study (Read Before Starting)

You will be asked to complete a series of tasks using the SynBioHub system. These tasks are designed to reflect common activities such as searching for biological parts, submitting data, and managing collections.

You will complete tasks in both SynBioHub1 and SynBioHub2. You will be told before you start which order to use the systems. If your participant ID is odd, you will start with SynBioHub1. If your participant ID is even, please start with SynBioHub2. 

The goal of this study is to understand user experiences with the system and to evaluate how well it supports common tasks.

After each task, you will be asked to fill out a table related to your experience.

Please read each task carefully and complete them in the order presented. Try to complete each task independently. If you encounter difficulties, please attempt to resolve them on your own before requesting assistance.

Each task includes a space where you can note anything that you found difficult or confusing. Please also record any assistance you received while completing the task.

---

# Task 1: Account Setup
Create a new account, access the system, and update your profile. Complete the tasks below for both SynBioHub1 and SynBioHub2 in the order you were assigned.

1. Navigate to a local version of SynBioHub1: http://localhost:7777 or SynBioHub2: http://localhost:3333, as assigned. 
1. Locate the option to register a new account in the top right of the screen.
1. Fill out all required boxes with relevant information. If this is your second time completing this task, create a user separate from the first account. Also, please make this user separate from the admin account created earlier.
1. To make things simpler, you can create a "sbh1" user for SynBioHub1 and a "sbh2" user for SynBioHub2.
1. Complete the registration process. 
1. Log out of the system.
1. Log back in using your credentials you used to create the account.
1. Navigate to your profile page in the top right.
1. Update your affiliation.
1. Save your changes.
1. Repeat the above steps for the other version of SynBioHub. You will need to register a second, different account for the second SynBioHub. 
1. Complete the survey table and accompanying questions for Task 1. Use ctrl+click on the link to open in a new tab. [Task 1: Account Setup](https://forms.gle/AdoeS23uSiBhaKMq7)

---

# Task 2: Discovery
Explore collections and search for a biological part.
 
1. Navigate to a local version of SynBioHub1: http://localhost:7777 or SynBioHub2: http://localhost:3333, as assigned.
1. Make sure you're the "sbh1" user if using SynBioHub1 or you're the "sbh2" user if using SynBioHub2. You can do this by clicking the user account button in the top right and seeing which account is logged in. 
1. Navigate to the home page. Click on browse design collections.
1. Open the collection, iGEM Parts Registry, and view its contents.
1. Change the filter to "Show All Objects". 
1. Type in “popS Receiver” into the search bar to filter the list of members of the collection.
1. Return to the home page.
1. Click search designs. 
1. Use the search feature to search for a biological part. In the search bar, type “LacI”.
1. Apply at least one filter to the search results. Let’s apply a part role filter, so:promoter. You should see 6 results. On SynBioHub1, this is done through advanced search while SynBioHub2 allows you to filter items in the sidebar.
1. Review the results list.
1. Repeat the above steps for the other version of SynBioHub. 
1. Complete the survey table and accompanying questions for Task 2. Use ctrl+click on the link to open in a new tab. [Task 2: Discovery](https://forms.gle/dGYXnARNkFtixcku7)

---
 
# Task 3: Visualize Content
Explore and interpret visualization features for a biological part or design.
 
1. Navigate to a local version of SynBioHub1: http://localhost:7777 or SynBioHub2: http://localhost:3333, as assigned.
1. Make sure you're the "sbh1" user if using SynBioHub1 or you're the "sbh2" user if using SynBioHub2.
1. Navigate to the Home page. 
1. Return to the search page. In the search bar, search for the biological part/design “BBa_F2620”
1. Open the part/design page with BBa_F2620 as the ID. 
1. Examine the metadata of the part.
1. Examine the displayed structure, components, or relationships.
1. Minimize and reopen some of the tables. On SynBioHub2, you can move the tables around as well. 
1. Click on the sequence object. Afterwards, return to the previous page. 
1. Return to the main part page and scroll to the component Sequence Visualization. Compare this to the sequence on the previous page. 
1. Click on the luxR part inside the Sequence Visualization. Afterwards, return to the previous page.
1. Check out the components table. Take note that the five parts in this table make up the entire BBa_F2620 Pops Receiver part. Click on the “BBa_R0040” part and take note of its visualization.
1. Once you have completed the above steps, repeat the steps for the other version of SynBioHub
1. Complete the survey table and accompanying questions for Task 3. Use ctrl+click on the link to open in a new tab. [Task 3: Visualize Content](https://forms.gle/Gxz1JjAy3nF7YQqW6)

---
 
# Task 4: Submission
Create a new collection and submit a biological part.
 
1. Navigate to a local version of SynBioHub1: http://localhost:7777 or SynBioHub2: http://localhost:3333, as assigned.
1. Make sure you're the "sbh1" user if using SynBioHub1 or you're the "sbh2" user if using SynBioHub2.
1. Return to the home page. 
1. Navigate to the submit panel.
1. Enter all required information for a new collection. Each time you do this, you need to create a unique new collection. 
1. Upload the provided part/design file for your current version of SynBioHub.
Provided File: [GeneticToggleSwitchDemo](https://github.com/SynBioHub/synbiohub3/blob/main/images/GeneticToggleSwitchDemo.xml)
1. Submit the part to the collection.
1. Click on the submission you submitted to make sure it was properly submitted.
1. Repeat the above steps for the other versions of SynBioHub.
1. Complete the survey table and accompanying questions for Task 4. Use ctrl+click on the link to open in a new tab. [Task 4: Submission](https://forms.gle/RGaWKDPoYf6W3szt5)

---
 
# Task 5: Curation
Locate your submitted part and update its information.

1. Navigate to a local version of SynBioHub1: http://localhost:7777 or SynBioHub2: http://localhost:3333, as assigned.
1. Make sure you're the "sbh1" user if using SynBioHub1 or you're the "sbh2" user if using SynBioHub2.
1. Navigate to the home page.
1. Go to your submissions section. Click on the collection you created in the previous task
1. Set the collection to show all objects. 
1. Filter the members of the collection to show Module1. 
1. Open the Module1 part.
1. Change the name of the part to "Genetic Toggle Switch". 
1. Change the description of the part to "This is the module for the genetic toggle switch". 
1. Make sure to save your changes.
1. Return to the previous page, which should be the collection page. 
1. Edit the mutable field “references”. Enter the PubMedID "31423466". 
1. Save your changes.
1. Repeat the above steps for the other version of SynBioHub. 
1. Complete the survey table and accompanying questions for Task 5. Use ctrl+click on the link to open in a new tab. [Task 5: Curation](https://forms.gle/N8aLreJTbMXoa8w77)

---
 
# Task 6: Share Content
Download, share, and make your collection publicly accessible.
 
1. Navigate to a local version of SynBioHub1: http://localhost:7777 or SynBioHub2: http://localhost:3333, as assigned.
1. Make sure you're the "sbh1" user if using SynBioHub1 or you're the "sbh2" user if using SynBioHub2.
1. Locate and open the collection you submitted in Task 4 and opened in Task 5.
1. Locate the download options and download the collection in SBOL format.
1. Locate the sharing options and generate or copy a shareable link.
1. Add the second user you created as an owner of the collection.
1. Navigate back to the collection containing your part.
1. Locate the option to make the collection public.
1. Publish the collection as a new public collection.
1. Once you have completed the above steps, please repeat them for the other version of SynBioHub.
1. Complete the survey table and accompanying questions for Task 6. Use ctrl+click on the link to open in a new tab. [Task 6: Share Content](https://forms.gle/139fr1i6DrQjuLgz9)

