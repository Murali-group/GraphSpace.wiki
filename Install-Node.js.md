Follow these steps to install Node.js:
1. Complete the following installation tutorial: https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04
2. You might encounter a `-bash: /usr/sbin/node: No such file or directory` error when you try running the command `node` in the terminal. Quoting the reason for this error from the Debian Technical Committee resolution draft, published in [mailing list](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=614907#108): 
   
   > 1.. The nodejs package shall be changed to provide /usr/bin/nodejs, not /usr/bin/node.  The package should declare a Breaks: relationship with any packages in Debian that reference /usr/bin/node.
   >
   > 2.. The nodejs source package shall also provide a nodejs-legacy binary package at Priority: extra that contains /usr/bin/node as a symlink to /usr/bin/nodejs.  No package in the archive may depend on or recommend the nodejs-legacy package, which is provided solely for upstream compatibility.  This package declares shall also declare a Conflicts: relationship with the node package.
   
   There are 2 ways to solve this:

   1. Install legacy node (_[More info](https://stackoverflow.com/a/21171188/4646197)_)
      ```
      sudo apt-get install nodejs-legacy
      ```
   2. Manually add a symbolic link (_[More info](https://stackoverflow.com/a/18130296/4646197)_)
      ```
      sudo ln -s `which nodejs` /usr/bin/node
      ```