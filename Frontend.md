This the frontend page.

## Why vue.js?
Vue is a progressive and modern javascript framework for building high-end frontends. Out of the three most known and popular javascript frameworks - React, Angular and Vue - Vue is the most recent one. We use Vue 2.6 for this project, but expecting to upgrade it to version 3 somewhere in the future. In our opinion, developing this web app with Vue was way easier than when we started developing it with React. We want to point out a few things that were difficult or not very elegant while using React:

- `states`: In React, we set up several states inside every component. In Vue, we set up a component-wide store for component-wide attributes and javascript attributes for component-intern states.
- `onChange`-handlers: In React we had to build custom `onChange`-handlers for every attribute in a form in every component. In Vue, we just use the `watch`-cycle.
- Requests to the backend: When we had to communicate with the backend (for example making a `get` request to get all families), we had to make a `getFamilies`-method in every component in React, that needed to get families. In Vue, we now outsource these kind of methods to the vuex-store, where we now can call it from every component, without having the need to rewrite the same piece of code every time ("single source of truth").

**Those three changes in addition with all the import statements we had to do in React made our code way less bulky and easier to read and understand.**

Of course, vue also has some caveats when comparing it with React, as the latter is longer on the market thus developed for a longer period of time:

- Testing: While using React, testing seemed easier and more "out of the box" than when using Vue.
- Like already said in the beginning, React is longer on the market, meaning that there is a chance that a third-party package available for React is not yet available for Vue. This is not a problem for us right now, as we don't use many third-party licenses, but we have to keep that in our minds nevertheless. Also, documentation and solutions on the internet (stackoverflow for example) are probably more advanced for React because of that. 

Nevertheless, those two bullet point is more of a "what could happen" than an actual problem for us right now, as our web app is pretty basic and not complex in terms of the structure.

**In conclusion, we are way more productive since we transitioned from using React to using Vue, as most of the things just seemed more natural and easier in Vue.**

## General Structure
The general structure of the frontend is shown below. We use an authentication-based system, where several subpages and functionalities are only available for logged in users. The `Home`, `DSGVO`, `Register` and `Login` pages are available without authentication. `Families`, `Files` and `Tags` can only be visited by authenticated users.
In order to provide a recognition value to the user, all pages use a similar and minimal layout. When switching pages, only the relevant sections of the page reloads (dynamical routing). Every notification/message we want the user to see - like a "Upload successfully" or Error-messages - is pushed as a snackbar on the top right of the display throughout all (sub-)pages.

## Routes
#### content
- `/` The Home Component, contains some text and a list of all public files. The content of this page is still subject to change.

- `/files` An overview of all visible files.
  - ~~`/files/create` The file upload form.~~
  - ~~`/files/uploaded/unconfirmed/confirm/:confirmationCode` The link in the file upload confirmation mail wich completes this file upload.~~
  - ~~`/files/uploaded/unconfirmed/:id` The deletion page for this file.~~
  - ~~`/files/:id` Shows the file with this id.~~
  - ~~`/files/edit/:id` Shows the edit page for this file.~~
  - TBD for new frontend

- `/tags` The overview page of the tags including a dialog for creating a new tag.

- `/families` The overview page of the families including a dialog for creating a new family.

#### user management
- `/login` A login form.
- `/register` A form to register. Will send an email after registering.
  - `register/:confirmationCode` The link in the register email which completes registration.
- `/profile` The users profile page.
- `/dsgvo` Shows the Datenschutzgrundverordung.

# DSGVO
The data privacy is purely written and contained in the frontend inside the `DSGVO.vue`.

# Third Party Libs
- `axios`: used for making REST-requests to the backend.
- `d3` and `js-levenshtein`: used to display feature model trees.
- `vuetify`: UI-component library embracing the Material UI design tokens.
- `vue-router` and `vuex`: libraries for routing and saving component-wide states.
- ~~`jest-sonar-reporter`: used for generation of the coverage report (which is used by sonarqube)~~

# Tests
TBD

# ESLint
TBD