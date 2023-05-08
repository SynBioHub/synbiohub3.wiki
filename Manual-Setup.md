## Getting Started

Note: The following instructions are for installing the frontend of SBH3, NOT THE BACKEND. For information on
getting the SBH3 backend setup locally, please see the README in the [/backend](https://github.com/SynBioHub/synbiohub3/tree/main/backend) directory of this repo.

### Manual Installation

Prerequisites - Install following software:

- [Node & NPM](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
- [Yarn](https://classic.yarnpkg.com/lang/en/docs/install)

Download or clone the repository on github. Then, make sure to install
all dependencies by running the following command in your terminal in the /frontend directory:

```bash
yarn install
```

In order to connect the frontend to your backend, go to the next.config.js file.
Then, change the env backendUrl variable to your backend's url.

Finally, run the development server:

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3333](http://localhost:3333) with your browser to see the frontend up and running :)