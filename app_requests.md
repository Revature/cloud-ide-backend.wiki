POST app_requests request body env_data object:

```JSON
{
    "image_id": 1,
    "user_email": "example@email.com",
    "session_time": 180,
    "runner_type": "temporary",
    "env_data": {
        "script_vars": {
            "git_url": "https://github.com/peplabs/helloworld",
            "git_repo_name": "helloworld"
        },
        "env_vars": {
            "git_token": "5698255e0df554c62b32ef7b3abee782d19403c0",
            "key1": "value1",
            "key2": "value2"
        }
    }
}
```
Note: Changes to scripts. Before we spoke about setting lifecycle hooks/scripts at request, going forward we will be coupling the scripts to machine images, and only need to inject variables.

 - image_id: integer ID of an image. For now we expect to only need one image, so we can use ID:1. Eventually we will need a dictionary mapping activity IDs or types to corresponding images. 
 - user_email: All we need is to uniquely identify a user. We won't need to re-authenticate. Pass the user email, and we will assume this user has already been authenticated by the requester, and will use a machine-to-machine token to make sure we trust the requester.
 - session_time: integer indicating the time this runner should be active, in minutes. Max 180 minute limit.
 - runner_type: string noting what type of runner, "permanent" or "temporary", is requested. For now only "temporary" is supported.
 - env_data: data structure for environment data including env variables and scripts variables
   - script_vars: contains key/value pairs for variables to be used by scripts
     - git_url: the URL of the copied activity repo, existing inside the user's git account
     - git_repo_name: the name of the git repo, used for setting up the workspace and opening the repo directory for user
   - env_vars: an object with any number of arbitrary environment variable key/value pairs.
     - git_token: string, access token from git used to allow push/pull/commit to/from the user's git repositories



