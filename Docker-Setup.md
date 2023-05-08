### Prerequisites - Install following software:

- [Docker](https://www.docker.com/)

### Installation steps:

1. Open terminal
2. Pull frontend image from docker hub by running `docker pull synbiohub/sbh3frontend:snapshot` in terminal
3. Open [docker desktop](https://docs.docker.com/desktop/)
4. Confirm that you see the `synbiohub/sbh3frontend` image in the `images` tab:
   <br />
   <br />
   ![Docker images](https://github.com/SynBioHub/synbiohub3/blob/6ad6eb4c3a184c97a9177c9bf691bea3ebc9bb94/frontend/images/docker_images.png)
   <br />
   <br />
5. Hover mouse over the image and click `Run`
   <br />
   <br />
   ![Run image](https://github.com/SynBioHub/synbiohub3/blob/6ad6eb4c3a184c97a9177c9bf691bea3ebc9bb94/frontend/images/run_image.png)
   <br />
   <br />
6. Expand `Optional settings` dropdown BEFORE clicking the `Run` button
7. In `Optional settings`, enter `3333` in the "Host port" text field
8. In `Optional settings`, add an environment variable with "Variable" `backend` and "Value" `[backend address of SBH w/o ending slash]`
   <br />
   <br />
   <img src="https://github.com/SynBioHub/synbiohub3/blob/6ad6eb4c3a184c97a9177c9bf691bea3ebc9bb94/frontend/images/settings.png" height="600">
   <br />
   <br />
9. Additionally, you'll need to add an environment variable with "Variable" `backendSS` and "Value" `[backend address of SBH w/o ending slash]` in the same manner as step 8.
10. Click `Run`
11. Go to the `Containers` section of docker desktop and verify that a container with `IMAGE` = `synbiohub/sbh3frontend:snapshot`, `STATUS` = `Running` and `PORT(S)` = `3333` exists
    <br />
    <br />
    ![Container running (second container)](https://github.com/SynBioHub/synbiohub3/blob/6ad6eb4c3a184c97a9177c9bf691bea3ebc9bb94/frontend/images/containers.png)
    <br />
    <br />
12. Open [http://localhost:3333](http://localhost:3333) with your browser to see the frontend up and running :)

Note: For easier setup, these instructions are catered towards users of Docker desktop, which is normally installed along with Docker.
Docker desktop is not necessary to run SBH3's frontend with Docker. All of the actions above that involve Docker desktop have corresponding Docker commands that can be executed in the terminal.
