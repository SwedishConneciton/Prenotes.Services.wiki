The Wiki is a work-in-progress so bare with us.  Thanks.

#Design patterns#

##Decorator#
Prenotes has a bunch of actions (i.e. services) that create, edit, find and delete things.  The things are code mapping to nodes in the database (i.e. our model).  Actions are pretty dumb.  As long as we provide parameters we could run any action without any checks.


