This the frontend page.

## General Structure
_TODO_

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

