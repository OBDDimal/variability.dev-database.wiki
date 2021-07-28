# Github

The ddueruem-web service uses a github repository to store uploaded feature-model files.
The current workflow for doing this is:
```
1. Creating a new branch based on the main branch, named after the uploaded file
2. Post the new file to the new branch
3. Create a pull request for the new branch
4. An administrator can then review the new file/changes to the existing file and accept or deny the pull request
5. The ddueruem-web application displays all files posted to github with an option to display only files that were merged into the main branch
```

## Implementation:

The application handles steps 1-3 are performed in the file `github_manager.py`, and each of the steps is handled by a separate function.  
The library `pyGithub` is used to implement the calls to the github API, and basic documentation for it can be found [here](https://pygithub.readthedocs.io/en/latest/reference.html)
The github that the files are stored in is specified by the variable `repo_name`. Furthermore, the user needs to provide a github token that has access to the specified repository, or the API will return a 404 error.  

Creation of new branches is handled by the method `create_branch()`. This method creates a new branch with the given name, but only if there is not a branch with that name in the repository already.  
The method `create_or_update_file()` writes the given content into a file of the specified name. To do that, it checks if there is an existing file with that name, and changes the content of that file if that is the case. The github API returns an error if you try to create a file that already exists, so this case distinction is necessary. Furthermore, to check whether a file already exists, the API only returns contents of directories but not files that are in sub-folders, so multiple API calls are required to check the entire file path.  
When creating a file in the repository, the application currently places them in either `files/public` or `files/private` depending on the accessibility settings provided for the file during the upload.  

Additionally, the method `create_new_pull_request()` tries to create a pull request with the given head branch. If there is already an existing pull request based on that branch, no further action is taken. Calling the API to get pull requests with the given branch as a head returns all pull requests instead for some reason so the existance of a matching pull request is confirmed manually.

Finally, the `github_manager` file provides the method `get_files_from_repo()`. This method returns a list of all files that were merged into the main branch. If full access is set to true, files from the directory `files/public` and `files/private` are returned, if full access is not given, files are only returned from `files/public`. No files are returned if the directories do not exist in the repository.

