Lab loading process writeup.
 
We are looking to add lab loading / saving functionality in a way that does not tightly couple code to the monolith we use to manage VM's.
We will accomplish this by creating hooks that will run bash scripts on events during the VM's lifecycle, for instance:
- On VM startup
- On User connection (we intend to load the lab onto the IDE HERE)
- On User disconnection (we intend to save the user's progress HERE)
- On VM spindown
Scripts can be assigned as part of the image definition (we will only be using a single image for PEP, with all basic installs). This system will be in place to guarantee full extensibility and productization. (eg, let's say that we would like to use this process for delivering full KASM desktops or for assessments-as-a-service.)
 
We have the ability to add any programs or files as part of the machine image - this is just a matter of creating an AMI on AWS. So, the cleanest way to add lab loading functionality is to add a command-line utility to the machine which loads & saves labs to S3 or GitHub. The best approach right now is to have an additional web service that receives requests from VMs to deliver or receive zipped files from all the users. We already have this sort of system prepared, which we were looking to use with FNMA. This allows us to avoid forcing our users to interact with GitHub to interact with labs.
 
We will provide environment-specific data for scripts via environment variables. Prior to the "On User connection" script, the request to retrieve a workspace will send environment variables to the VM. So, by combining the ability to provide custom CLI utilities, scripts, and env variables, we can run a script such as `npm run labs-utility load ${current_user} ${lab} ${directory}` and `npm run labs-utility lave ${current_user} ${lab} ${directory}
 
There is one last item to consider: identification & authorization of a VM to access lab content. We are planning to have a unique identifier for every VM, labelled "external_hash". We could hide the value of the hash from the user by assigning low privileges to the user interacting with the pod. Any utility that we create could authenticate itself with our own services by comparing external_hash to saved values, verifying that they have the permissions to access certain lab content, etc. Therefore, the scripts  `npm run labs-utility load ${current_user} ${lab} ${directory} /usr/external_hash.txt` and `npm run labs-utility lave ${current_user} ${lab} ${directory} /usr/external_hash.txt` can be made totally secure.
 
For the first iteration, we are not looking to save the user's progress on labs, although this would be great to have in the future. Labs are intended to be completed within ~10 minutes. The final project, which is intended to take a few days of work, can be saved to the user's own GitHub, this would be a great introduction to the practical use of Git.