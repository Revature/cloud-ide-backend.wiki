POST app_requests request body env_data object:

```JSON
{
  "image_id": 1,
  "user_email": "example@email.com",
  "session_time": 180,
  "runner_type": "temporary"
  "env_data": {
    "git_token": "5698255e0df554c62b32ef7b3abee782d19403c0",
    "git_url": "https://github.com/Revature/cloud-ide-backend.git"
    "scripts": [
      {
        "hook": "on-connect",
        "script": "f72627f3-1019-4477-9f92-0f204ab90122"
      },      
      {
        "hook": "on-start",
        "script": "902a702e-67bf-4888-9c6b-d6f18f5db3c3"
      }
    ],
    "env_vars": {
      "key": "value",
      "key2": "value2"
    }    
  }  
}

```


 - image_id: integer ID of an image. For now we expect to only need one image, so we can use ID:1. Eventually we will need a dictionary mapping activity IDs or types to corresponding images. 
 - user_email: All we need is to uniquely identify a user. We won't need to re-authenticate. Pass the user email, and we will assume this user has already been authenticated by the requester, and will use a machine-to-machine token to make sure we trust the requester.
 - session_time: integer indicating the time this runner should be active, in minutes. Max 180 minute limit.
 - runner_type: string noting what type of runner, "permanent" or "temporary", is requested. For now only "temporary" is supported.
 - env_data: data structure for environment data including env variables and scripts
   - git_token: string, access token from git used to allow push/pull/commit to/from the user's git repositories
   - git_url: the URL of the copied activity repo, existing inside the user's git account
   - scripts: array of script objects, for attaching scripts to lifecycle hooks. When we spoke of this we said we would take in an arbitrary string for execution, but we have concluded this is an unnecessary security risk. We will store the script instructions in a table and can attach the script by ID
     - hook: string value representing where in the lifecycle this script should be invoked
     - script: identifier for the script
   - env_vars: an object with any number of arbitrary environment variable key/value pairs.

