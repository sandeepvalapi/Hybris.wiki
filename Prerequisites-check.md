For Mac users,

For environment variables 

Create ~/.bash_profile using below commands 
``touch ~/.bash_profile``

Then add JAVA_HOME path in .bash_profile file. So, when ever terminal starts with bash profile then envt varibales are set

export JAVA_HOME=/PATH to JDK/Contents/Home


Its possible that your terminal is defaulting to sh instead of bash. You can verify this by 

```
echo $SHELL
/bin/tcsh
```

To change this to bash, you can go into your Terminal -> Preferences -> Startup tab, and change "Shell Opens With:" from "Default login shell" to Command and value "/bin/bash".

Alternately, you can change your default shell by executing the following command at the command prompt:

`chsh -s bin/bash`

After you do one of these, open a new shell window, and your .bash_profile should be sourced.


Configure Verfied Keys 
Follow below link for setting verified identity
http://blog.brew.com.hk/verified-commits-github/
