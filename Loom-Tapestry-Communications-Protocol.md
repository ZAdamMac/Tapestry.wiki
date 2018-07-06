In order to streamline development of both projects as separate entities, it is necessary to have a clear and concise definition of the communications protocol used between each. As the Loom Repo is marked private, it falls to github user ZAdamMac to maintain a synchronisation of the two copies. In the event the Loom repo is ever marked public, then the most-recently-edited version of the protocol shall be considered "current".

# Initial Authentication
Initial Authentication shall be by means of Tapestry making an HTTP GET request to the `authenticate` endpoint, using SSL Client Authentication as described in the TLS standard. This can result in the following three states:
* Tapestry rejects the connection because the Loom Server Ceritificate is not to its satisfaction;
* Loom rejects the connection because the Client certificate is not valid, and it therefore cannot authenticate;
* Loom is satisfied and proceeds to process the authentication request.

Loom `authenticate` will check the client's identity against a list of allowed clients stored in `library.db`. If the client is acceptable the script will return HTTP 200 with the authentication token included in a header. The exact generation of the authentication token is subject to further development.

After authentication, Tapestry should then invoke `fetch_metadata` to fetch the current metadata JSON object, which Loom will return after compiling.

# Uploading New Backups to Loom
Before uploading, as a safety catch, Tapestry should refer to the metadata it was passed during authentication to ensure there is room available and that the blocks it is intending to upload are all less than loom's maximum block size value. Tapestry *should* then throw its own error, but also include error handling since loom will, itself, raise errors.

Tapestry will then iterate over the blocks it intends to upload, issuing POST requests, with auth token, to `upload_package`. Tapestry's design should be such that the script will not proceed to the second/fifth/nth block without completing the first - have `upload_package` return an indication when done. 

Tapestry should also keep a record of any blocks that fail to later re-attempt - and re-attempt up to a certain number of times as configured locally. All files successfully uploaded should be deleted (unless disabled), but files not uploaded should ALWAYS be retained.

After all the blocks have been uploaded, Tapestry needs to call `update_metadata` to manually prompt the librarian script. Update metadata should return a 200 with a header which either indicates complete success or a mismatch between the Tapestry-predicted and Loom-experienced values. In the event of a mismatch, a JSON of the diff should also be sent for Tapestry to consider. Finally, Tapestry invokes `authenticate` with a header `expire:True` to invalidate the token.

# Requesting Backup Records from Loom
After authenticating, Tapestry requests GET from `fetch_metadata`. If no `machine` header-argument is provided, a JSON list of machines under that client is returned. If the machine header is provided, a JSON object which is a dictionary of `date:type,size` pairs is returned, where type is either inclusive or default. Tapestry is meant to use these informational objects to describe to the user what information is available and allow them to make a selection.

Upon selection, Tapestry will query `fetch_package` with the machine and date in the headers. `Fetch_Package` then provides a simple response which is a JSON list of exact-to-the-filename packages to fetch - Tapestry must then query `fetch_package` iteratively over that list, providing authentication, to fetch each in sequence. Much like uploading, downloading must be a blocking process (to minimize server performance impacts). Finally, Tapestry invokes `authenticate` with a header `expire:True` to invalidate the token.