Requirements:
- Text editor (nano is used)
- curl
- wget
- gpg

**Run all the commands as the user created for the Gorum instance and run it in the same directory of the Gorum instance (e.g. user gorum and directory /home/gorum/)!**
> cd /home/gorum/ && su gorum

First to verify the binary add the GPG key
> gpg --keyserver keyserver.ubuntu.com --recv-key 3492CF41B180F9A3E936F21F162BF905EF2EF962 && gpg --edit-key 3492CF41B180F9A3E936F21F162BF905EF2EF962

_Maybe you need to install dirmngr first_
> sudo apt install dirmngr

Now set the trust level by typing in `trust` and enter, set it to 3 (or higher if you want to/trust me).
Finally quit by typing `quit` and enter.

Then you need to create an executable update script, let the name be `update-gorum.sh`
> nano update-gorum.sh && chmod +x update-gorum.sh

And put in there the following code.
```
#!/bin/bash

echo -e "\nGetting new versions..."
GORUM_VERSION=v$(curl -sL "https://api.github.com/repos/ltheinrich/gorum/releases/latest" | grep -E "https.*gorum.asc" | cut -d '"' -f 4 | cut -d '/' -f 8 | sed 's/v//g')
CLIG_VERSION=v$(curl -sL "https://api.github.com/repos/ltheinrich/clig/releases/latest" | grep -E "https.*clig.asc" | cut -d '"' -f 4 | cut -d '/' -f 8 | sed 's/v//g')

echo -e "\nDeleting old files..."
rm -f gorum; rm -f gorum.asc
rm -f clig; rm -f gorum.asc

echo -e "\nDownloading Gorum..."
wget -q -O gorum https://github.com/ltheinrich/gorum/releases/download/${GORUM_VERSION}/gorum
wget -q -O gorum.asc https://github.com/ltheinrich/gorum/releases/download/${GORUM_VERSION}/gorum.asc

echo -e "\nDownloading clig..."
wget -q -O clig https://github.com/ltheinrich/clig/releases/download/${CLIG_VERSION}/clig
wget -q -O clig.asc https://github.com/ltheinrich/clig/releases/download/${CLIG_VERSION}/clig.asc

echo -e "\nVerifying Gorum using GPG..."
gpg --verify gorum.asc gorum && rm gorum.asc && chmod +x gorum

echo -e "\nVerifying clig using GPG..."
gpg --verify clig.asc clig && rm clig.asc && chmod +x clig

echo -e "\nFinished! Start using Gorum and clig."
```

**Finished!** Now run it.
> ./update-gorum.sh

**Tip**: Execute all your updates as the user created for the Gorum instance and in the Gorum installation's directory