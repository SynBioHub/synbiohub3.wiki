# Task 0: SynBioHub Installation

## Prerequisites

- Check whether Docker is installed.
- If not, download Docker Desktop:

  - Mac: https://docs.docker.com/desktop/install/mac-install/
  - Windows: https://docs.docker.com/desktop/install/windows-install/
  - Linux: https://docs.docker.com/desktop/install/linux/

- Check whether Git is installed:

```bash
git -v
```

If Git is not installed, download it from:

https://git-scm.com/downloads

- Check whether node is installed:

```bash
node -v
```

If node is not installed, download it from:

https://nodejs.org/en/download

---

## Create Workshop Directory

Open a Terminal / Command Prompt and create a new folder:

```bash
mkdir SynBioHubWorkshop
cd SynBioHubWorkshop
```

---

## Clone and Start SynBioHub

Run the following commands:

```bash
git clone -b snapshot https://github.com/synbiohub/synbiohub2-docker

docker compose -f ./synbiohub2-docker/docker-compose.yml up
```

You should see the SynBioHub Docker process running inside Docker Desktop.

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

---

### Part 2 — Technical Details

1. Click **Show Advanced Options**
2. Enable advanced options
3. Change URI Prefix to:

```text
https://synbiohub.org
```

This enables data uploads.

---

### Part 3 — Admin Account

Fill in all required fields to create the initial administrator account.

Click:

**Create My SynBioHub**

---

## Upload Data

Using the provided file:

```text
igem-to-upload-script.zip
```

1. Unzip the file inside your workshop folder
2. Open the extracted folder
3. Run:

```bash
node upload.js
```

You should see output showing files being read and uploaded into SynBioHub.

---

## Verify Upload

After upload completes:

1. Go to the SynBioHub home page
2. Click **Search Designs**

You should now see the uploaded data.

---

# Task 1: Account Setup

Create a new account, access the system, and update your profile. Complete the tasks below for both SynBioHub1 and SynBioHub2 in the order you were assigned.

- Navigate to your local version of SynBioHub1:

```text
http://localhost:7777
```

1. Locate the option to register a new account in the top right of the screen.
1. Fill out all required boxes with relevant information
1. Complete the registration process. If this is for SynBioHub2, make a user separate from the first account. 
1. Log out of the system
1. Log back in using your credentials you used to create the account
1. Navigate to your profile page in the top right
1. Update your affiliation
1. Save your changes
1. Repeat the above steps for SynBioHub2. The default address for SynBioHub2 is http://localhost:3333/. You will need to register a second, different account for SynBioHub2. 
1. Complete the survey table for Task 1.

