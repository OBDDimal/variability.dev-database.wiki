## Models:
  - Tags for feature models are not implemented yet (no GUI to create them or add them to feature-models)
  
## Github:
  - Finished analyzed results are currently written into the database and not committed to github
  - Private files are currently in the same repository as public files, just in another path. This should be changed to either different branches or repositories
  - Github token is loaded from environment variables so far, should be changed to command based parameters
## Frontend:
  - /files/\<hash\>/ route does not display information on available analysis results for the respective file yet (unimplemented)

## Analysis:
  - No notification email is sent once a container concludes 