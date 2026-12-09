# Data transfer nodes
While we encourage using the Globus end point where possible, we also have more traditional data transfer nodes (DTNs) for use with rsync/scp and similar. 

## Access
All members of the university can access the DTNs via 
```console
dtn.rdf.ic.ac.uk 
```
using SSH/rsync/scp/sftp or similar tools. Please connect using your university username and password

The host will report one of the following fingerprints:

* 1024 SHA256:BgW7srxckEbohkH0dNVDScKpdRnQt1IJFeAxOt3j7V4 (DSA)
* 256 SHA256:wPpVeJKjgKs1hm9MuTbNNYe9CDTYC/XGzQpSVG3Sswg (ECDSA)
* 256 SHA256:SVShxJOUqcYCvtJ2v6ByMeplFS5roeEhfORXo9vGatc (ED25519)
* 3072 SHA256:TkXbJZg2rERvbVFX7Xegvaymz0sOj6K7uDOiWvbZSMA (RSA)

Do note that due to security concerns, key-based authentication is disabled for the login-nodes. Users will need to login using their college username and password.

## Scratch home
This service is only for moving data on/off the RDF-Active. Your home directory should be considered ephemeral and will be deleted after 30 days of inactivity. These nodes have very limited local storage so please do not upload large files to the local home. 

## RDF-Active
You can find the full RDF-Active by navigating to `/rdf-active.ic.ac.uk/research` using the `cd` command. You will only be able access directories for which you are a member of the allocation access group. Please talk to your supervisor if you need additional access to any data.

## CPU limits
As with cluster logins, there is a limit to the amount of CPU that can be used. The DTNs use a similar system to hx2 cluster where 4 free CPUs are assigned to a given user and if multiple connections are made by the same user to the same DTN then they will all be assigned to the same CPUs to prevent abuse.

## Restricted commands
This service is only to be used to transfer data, for this reason a very limited number of commands have been made available. If you require a command to be enabled please raise a support ticket and we will see if we can help.

## Monthly reboot
Each node will reboot at least once a month. This will normally happen on the week matching their hostname, for example rdf-dtn-01 will reboot Wednesday morning in the first week of any month. 
