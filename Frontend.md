This the frontend page.

## General Structure
_TODO_

## Routes
#### content
- `/` The Home Component, contains some text and a list of all public files.

- `/files` An overview of all visible files.
  - `/files/create` The file upload form.
  - `/files/uploaded/unconfirmed/confirm/:confirmationCode` The link in the file upload confirmation mail wich completes this file upload.
  - `/files/uploaded/unconfirmed/:id` The deletion page for this file.
  - `/files/:id` Shows the file with this id.
  - `/files/edit/:id` Shows the edit page for this file.

- `/tags` The overview page of the tags.
  - `/tags/create` The create page for a new tag.

- `/families` The overview page of the families.
  - `/families/create` The create page for a new family.

#### user management
- `/login` A login form.
- `/register` A form to register. Will send an email after registering.
  - `register/:confirmationCode` The link in the register email which completes registration.
- `/profile` The users profile page.
- `/dsgvo` Shows the Datenschutzgrundverordung.

# DSGVO
The data privacy is purely written and contained in the frontend inside the `Dsgvo.tsx`.

# Third Party Libs
- `sweetalert2` and `sweetalert2-react-content`: used for fancy dialogs
- `react-select` and `react-select-event`: used for fancy autocompletes that can also create entries on the fly
- `react-tabulator`: used for fancy tables
- `jest-sonar-reporter`: used for generation of the coverage report (which is used by sonarqube)

# Tests
Currently only the `FileCreate.tsx` is tested properly. We do not continue writing other tests since it is very likely we don't continue with using `React`.

# ESLint
Execute ESLint to autoformat like this:
`yarn eslint src/. --ext .jsx,.js,.tsx,ts --fix`

