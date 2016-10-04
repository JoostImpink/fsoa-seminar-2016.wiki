##Public-key encryption

### Public-key encryption

Public-key encryption allows identification without the use of passwords. The mechanism is based on a keypair: a private key and a public key (the private key consists of large prime numbers that are close-to-impossible to derive from the public key).

Some further explanation is here [public-key encryption for non-geeks](https://blog.vrypan.net/2013/08/28/public-key-cryptography-for-non-geeks/)

### Your keypair on WRDS

The first time you remotely logged in on WRDS, a keypair was generated in `~/.ssh/` (where `~` is your home folder, and `.ssh` is a hidden folder).

Navigate to this folder: `cd ~/.ssh`

Take a look at the files there: `ls -al` (`ls` is short for list, `-al` are options to show all properties and show hidden files)

The public key: `cat id_rsa.pub` (tell the world)

The private key: `cat id_rsa` (keep private)

### Settings on Github

Login to your github account, and select 'Settings' (dropdown top right). In settings, select 'SSH and PGP keys'. Select 'New SSH Key', and paste the public key.

Now you can use SSH on WRDS' servers and work with your github repositories without needing to type passwords.
