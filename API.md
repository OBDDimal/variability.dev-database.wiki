# The ddueruem-web API

## Available routes:
* **/api/**: Displays a list of all available API routes
* **/api/feature-models/**: Used to display a list of all feature models or add a new feature model
* **/api/feature-model/\<hash\>/**: Shows details about a specific feature model
* **/api/feature-model/\<hash\>/analysis/**: Shows information about the analysis state and results of a specific feature model

## /api/feature-models/
**Method GET**:  
Used to display a list of all available feature models in json format  
Responses follow the following scheme:  
```
{  
  "meta" : {
    "total_elements": int,   the total amount of matching objects in the database, independent of pageinations,
    "page_size":      int,   the amount of objects per request,
    "page_number":    int,   the number of the current returned page,
  },
  "data" : [
    {
      "name":         str,   the name of the file
      "format":       str,   the format of the file, currently supported is 'DIMACS'
      "description":  str,   the description of the file
      "author":       str,   the author of the file
      "source":       str,   the source of the file
      "license":      str,   the license of the file
      "hash":         str,   sha256 hash of the files contents,
    }, ...
  ]
}
```
Supported request parameters:
* _page_size_: **int**, Maximal amount of data to be returned in a single request.
  * default value: 20
  * values below 1 get defaulted back to 20
  * values above 100 get capped at 100
* _page_; **int**, the page number that should be returned
  * default value: 1
  * values below 1 get defaulted back to 1
* _order-by-property_: **str**, Attribute to order the results by. Supported attributes are defined by the method `get_sortable_fields()` in the File model.  
Currently supported are the following fields: `name`, `format`, `description`, `author`, `source`, `hash`  
If the property is preceeded by a `-` the list is sorted descending instead
* _filter categories_: Allows the user to filter the result based on regular expressions for different properties. Supported properties are defined by the method `get_filter_categories()` in the File model.  
Currently the following properties are supported: `name`, `format`, `description`, `author`, `source`, `license`, `hash`

**Method POST**:  
Used to add a new feature model to the database. Expected parameters are:
* _file_:        **file**,      the file that should be uploaded. The file name and content are adopted into the database
* _description_: **str**,       description of the feature model and its contents
* _format_:      **str**,       format of the feature model, currently only supports 'DIMACS'
* _author_:      **str**,       author of the feature model
* _source_:      **str**,       source of the feature model
* _license_:     **str**,       the license under which the feature model can be used
* _tags_:        **list(str)**, a list of all tags that the feature model should be tagged with
* _public_:      **boolean**,   indicates if the uploaded feature model should be publicly accessible by every user

**Other methods**:  
Result in a HTTP 405 (METHOD_NOT_ALLOWED) error as those methods are currently not supported

## /api/feature-model/\<hash\>/

**Method GET**:  
Returns details for a database file that matches the provided hash.  
Responses follow the following scheme:
```
{
  "name":         str,   the name of the file
  "format":       str,   the format of the file, currently supported is 'DIMACS'
  "description":  str,   the description of the file
  "author":       str,   the author of the file
  "source":       str,   the source of the file
  "license":      str,   the license of the file
  "hash":         str,   sha256 hash of the files contents,
  "content":      str,   the content of the file, as a single string
}
```
**Other methods**:
Result in a HTTP 405 (METHOD_NOT_ALLOWED) error as those methods are currently not supported

## /api/feature-model/\<hash\>/analysis

**Method GET**:  
Supported, not implemented yet tho.

**Method POST**:  
Starts or queues a new analysis for the feature model matching the given hash.  
Expected parameters:
* _feedback-email_: **str**, the email address that gets notified over the analysis results
* _resources_: **str**, the maximal RAM and CPU usage for the process. Has the format `int-int`.  
Valid options are defined by the dictionariy `RESOURCE_OPTIONS` in dockerManager models.  
Current supported options are `4-1`, `32-1` and `32-16`

If the provided hash does not match an existing feature model, a 404 error is returned

**Other Methods**:
Result in a HTTP 405 (METHOD_NOT_ALLOWED) error as those methods are currently not supported