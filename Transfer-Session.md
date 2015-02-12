When transferring a file you create a session with the following info and send it to receiver:

* File-Length
* File-Hash

Receiver responds with Start-Range and then starts requesting data in case the transfer needs to be resumed.