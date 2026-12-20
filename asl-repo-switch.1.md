% asl-repo-switch(1) asl-apt-repos
% AllStarLink
% December 2026

# NAME
asl-repo-switch - Change the AllStarLink package repository channels

# SYNOPSIS
**/usr/bin/asl-repo-switch**

**/usr/bin/asl-repo-switch** **-l** ( **main** | **beta** | **devel** )

**/usr/bin/asl-repo-switch** **-r**

**/usr/bin/asl-repo-switch** **-h**

Optional arguments :

**-l** *LEVEL*
: use the **main** channel only, **main** and **beta**, or **main**,
  **beta** and **devel**

**-r**
: reset /etc/apt/sources.list.d/allstarlink.list to the stock file
  (the **main** channel only)

**-h**
: show usage

With no arguments, print the release and channels that are enabled.

# DESCRIPTION
The AllStarLink package repository has three channels (components):

**main**
: production releases

**beta**
: packages being tested before release

**devel**
: development packages. Do not use **devel** unless a developer has
  asked you to.

asl-repo-switch sets which channels apt uses, by rewriting
/etc/apt/sources.list.d/allstarlink.list. It must be run as root. Run
"apt update" afterwards to refresh the package lists.

The **-l** and **-r** options cannot be used together.

# EXAMPLE
To install the beta packages once and then go back to the main channel:

```
sudo asl-repo-switch -l beta
sudo apt update
sudo apt upgrade -y
sudo asl-repo-switch -l main
```

# FILES
/etc/apt/sources.list.d/allstarlink.list
: The apt source for the AllStarLink repository

/etc/apt/keyrings/allstarlink.gpg
: The repository's signing key

# BUGS
Report bugs to https://github.com/AllStarLink/asl-apt-repos/issues

# COPYRIGHT
Copyright (C) AllStarLink under the terms of the AGPL v3.
