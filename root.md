The printer appears to be running a rather vanilla version of [[Armbian]], with an [[ssh]] server installed and running. In any case is it Debian based, and uses Debian repos for packages.

Default login is
* user: sovol
* pass: sovol

The sovol user is authorized to run sudo, therefore executing `sudo sh` is all it takes.

remote root login is disabled by default, regardless whether interactive authentication or key based authentication is used.  Change that in  /etc/ssh/sshd_config. Key authenticated login for user sovol is possible without change to sshd_config, so is it for users you may want to add.
