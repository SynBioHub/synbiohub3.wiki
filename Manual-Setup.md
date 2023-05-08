## Getting Started

Note: The following instructions are for installing the frontend of SBH3, NOT THE BACKEND. For information on
getting the SBH3 backend setup locally, please see the README in the [/backend](https://github.com/SynBioHub/synbiohub3/tree/main/backend) directory of this repo.

### Manual Installation

Prerequisites - Install following software:

- [Node & NPM](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
- [Yarn](https://classic.yarnpkg.com/lang/en/docs/install)
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

Download or clone the repository from github to a conveniently located directory on your machine:

```bash
git clone https://github.com/SynBioHub/synbiohub3.git
```

Next, make sure to install all dependencies by running the following command in your terminal in the /frontend directory:

```bash
yarn install
```

In order to connect the frontend to your backend, go to the `env.development` file in the `/frontend` directory.
Then, change the `backend` & `backendSS` variable to your local backend's url:

<img width="368" alt="image" src="https://user-images.githubusercontent.com/46228661/236916790-66b446d7-16ff-4819-847e-fe3ca2199b7d.png">

Finally, run the development server:

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3333](http://localhost:3333) with your browser to see the frontend up and running :)