For Mac users,

For environment variables 

![Image1](https://github.com/sandeepvalapi/Hybris/blob/master/Screenshot%202020-03-07%20at%2010.01.49%20AM.png)

Create ~/.bash_profile using below commands 
touch ~/.bash_profile
Then add JAVA_HOME path in .bash_profile file. So when ever terminal starts with bash profile then envt varibales are set

Its possible that your terminal is defaulting to sh instead of bash. You can verify this by 

$ echo $SHELL
/bin/tcsh

To change this to bash, you can go into your Terminal -> Preferences -> Startup tab, and change "Shell Opens With:" from "Default login shell" to Command and value "/bin/bash".

Alternately, you can change your default shell by executing the following command at the command prompt:

chsh -s bin/bash

After you do one of these, open a new shell window, and your .bash_profile should be sourced.