Accessing a service that's running on port 39037 on a machine I can ssh into

`ssh -L 8181:127.0.0.1:39037 some.server.iguess`

Afterwards you have a new login via ssh and the tunnel will exist as long as the login is active.