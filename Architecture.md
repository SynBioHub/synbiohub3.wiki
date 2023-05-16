## Technologies

Synbiohub3's frontend is built using the [React](https://react.dev/) library and the [Next.js](https://nextjs.org/) framework. Next.js allows for both server & client side rendering. [Redux](https://redux.js.org/) is used for sharing state between React components in a way that avoids the infamous horror of React property nesting. The frontend is also containerized using [Docker](https://www.docker.com/). Of course, the frontend is built using [JavaScript](https://www.javascript.com/)/[Node.js](https://nodejs.org/en). Currently, the project uses [Yarn](https://yarnpkg.com/) as its package manager.

Click on any of the links in the paragraph above to learn more about the technologies the frontend uses.

## Structure

There are 6 main directories in the frontend code:

1. pages
2. components
3. redux
4. sparql
5. styles

The purpose of each of these directories is detailed below.

### [pages directory](https://github.com/SynBioHub/synbiohub3/tree/main/frontend/pages)

The `pages` directory defines the routing of the application. For more info on how the files in `pages` determine the routing of the app, visit [Next.js routing documentation](https://nextjs.org/docs/pages/building-your-application/routing).

Essentially, each file in the pages directory can be viewed as a top-level react component for any rendered interface in the application.

#### Notable files

The [`_app.js`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/pages/_app.js) file is the top-level React component of the entire application. For info on configuring the file, visit [Next.js documentation](https://nextjs.org/docs/pages/building-your-application/routing/custom-app).

The [`[...view.js]`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/pages/%5B...view%5D.js) file is the top-level React component for all of the app's viewing interfaces (component definition, collection, etc.).

The [`/api`](https://github.com/SynBioHub/synbiohub3/tree/main/frontend/pages/api) directory is used to create api endpoints hosted by the frontend. API ENDPOINTS SHOULD ONLY BE CREATED HERE WHEN ABSOLUTELY NECESSARY (api should be defined in the backend). There's only one file in here, which is an api endpoint that acts as a proxy for SynBioHub's [web of registries endpoint](https://wiki.synbiohub.org/api-docs/#retrieve-from-web-of-registries) to avoid [CORS errors](https://www.contentstack.com/docs/developers/how-to-guides/understanding-and-resolving-cors-error/).

### [components directory](https://github.com/SynBioHub/synbiohub3/tree/main/frontend/components)

The `components` directory is used to store React components which are used in the `pages` directory (see above section). This is to prevent the files in `pages` from being overwhelmingly long, as well as give developers the opportunity to reuse components throughout the application. To gain a better understanding of what React Components are, visit React.js's [Components and Props](https://legacy.reactjs.org/docs/components-and-props.html) documentation (props are how data is traditionally passed between React components).

#### Notable files/folders

The [`TopLevel.js`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/components/TopLevel.js) provides a reusable wrapper for each of the application's pages. It handles validation of authentication, whether or not errors should be rendered on the screen, displaying a download's status, showing of the navigation bar, and more.

The [`Reusable`](https://github.com/SynBioHub/synbiohub3/tree/main/frontend/components/Reusable) directory contains components that are commonly used throughout SBH3's frontend, including loading animators & customizable tables.

The [`Admin`](https://github.com/SynBioHub/synbiohub3/tree/main/frontend/components/Admin) directory contains components for each of the Admin panel's screens.

The [`Viewing`] directory contains components for rendering SynBioHub3's [SBOL](https://sbolstandard.org/) viewing interfaces. [`Shell.js`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/components/Viewing/Shell.js) acts as a wrapper for each viewing interface, [`SidePanel.js`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/components/Viewing/SidePanel.js) renders the viewing interface's side panel, and the [`PageJSON`](https://github.com/SynBioHub/synbiohub3/tree/main/frontend/components/Viewing/PageJSON) directory contains all the code for enabling developers to [define interfaces using custom JSON files](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/CUSTOMIZE.md). 

### [redux directory](https://github.com/SynBioHub/synbiohub3/tree/main/frontend/redux)

The `redux` directory is used to implement [Redux](https://redux.js.org/) functionality, which allows the app's components to share state in a more organized way. For more information about Redux & its terminology, visit the [Redux documentation](https://redux.js.org/).

#### Notable files

The [`actions.js`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/redux/actions.js) file is where all of the [Redux actions](https://redux.js.org/tutorials/fundamentals/part-3-state-actions-reducers#designing-actions) are defined.

The [`reducers.js`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/redux/reducers.js) file is where all of the [Redux reducers](https://redux.js.org/tutorials/fundamentals/part-3-state-actions-reducers#writing-reducers) are defined.

The [`types.js`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/redux/types.js) file is where all of the [action types](https://redux.js.org/tutorials/fundamentals/part-2-concepts-data-flow#actions) are defined.

And finally, the [`store.js`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/redux/store.js) file is where the [Redux store](https://redux.js.org/tutorials/fundamentals/part-4-store) is created (the object that holds all Redux state).

### [sparql directory](https://github.com/SynBioHub/synbiohub3/tree/main/frontend/sparql)

The `sparql` directory is where most of the [SPARQL](https://en.wikipedia.org/wiki/SPARQL) (data-fetching) functionality is implemented. This allows the frontend to query SynBioHub's triplestore database (likely [Virtuoso](https://virtuoso.openlinksw.com/)).

#### Notable files/folders

The [`tools`](https://github.com/SynBioHub/synbiohub3/tree/main/frontend/sparql/tools) directory contains helper methods for getting the result of a SPARQL query (see [`getQueryResponse.js`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/sparql/tools/getQueryResponse.js)).

SPARQL query templates are defined in and exported from this directory ([`getTypes.js`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/sparql/getTypes.js), [`getDetails.js`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/sparql/getDetails.js), etc.).

### [styles directory](https://github.com/SynBioHub/synbiohub3/tree/main/frontend/styles)

The `styles` directory is where all of the app's [CSS modules](https://css-tricks.com/css-modules-part-1-need/) are defined for styling purposes. These .module.css are usually named after the page they apply to. They must be imported into corresponding React components in order to be used.

#### Noteable files

The [`globals.css`](https://github.com/SynBioHub/synbiohub3/blob/main/frontend/styles/globals.css) file is used to define the global styles of the application (such as how links render throughout the app, the html body style, etc.).