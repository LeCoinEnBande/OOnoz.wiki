If you have the project loaded into Pharo and you want to switch of branch you have two ways:

###First: the painful one

You can clone a local repository and load each package by hand with Monticello.

###Second: the easiest one

You can execute this piece of code:

OODevHelper installNewBranch: 'XXX'

Where XXX is your branch name. For example: 'cf_basicMCQ'