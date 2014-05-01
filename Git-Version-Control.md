Git versions are points in time snapshots of the code.


========
Helpful git command line commands:
========

Get a copy of a remote repository onto your local machine:  
*git clone https://github.com/dirty-mechanics-3932/training training*


Revert local changes to last commit:  
*git checkout .*

Push locally committed files to a remote repository:  
*git push https://<username>@github.com/dirty-mechanics-3932/training/*

Get an update from a remote repository (merge repository to local copy):  
*git pull https://<username>@github.com/dirty-mechanics-3932/training/* 

Reset changes in local copy that were not yet staged:  
*git reset*

Reset changes in local copy that were not yet committed:  
*git checkout -- .*

Switch to another branch with "force" flag:
*git checkout testbot -f*

Force a switch from your working copy back to the head of another branch:  
*git pull --rebase https://adamzg@github.com/daniel-ruess/FRC-3932 robot-fire-control*

Clean up files that were added that you don't want to keep:  
*git clean -fd*

Find out what remote repositories are associated with a local checkout:  
*git remote -v*

Compare branch "testbot" with working copy in current directory:  
*git difftool testbot .*

Find and restore a deleted file:<br>
*Adam-Gresh-MBP-2:FRC-3932 agresh$ git rev-list -n 1 HEAD -- src/org/dirtymechanics/frc/FireButtonEventHandler.java*<br>
*e834242ca0972d7c21e191ffdc9f7c8d333ee697*<br>
*Adam-Gresh-MBP-2:FRC-3932 agresh$ git checkout "e834242ca0972d7c21e191ffdc9f7c8d333ee697" src/org/dirtymechanics/frc/FireButtonEventHandler.java*<br>
*Adam-Gresh-MBP-2:FRC-3932 agresh$ ls src/org/dirtymechanics/frc/FireButtonEventHandler.java*<br>


Sometimes things go wrong.  You run some commands, you get lost and somehow it seems like you are no longer in sync with the remote repository.  Your diff commands don't seem to reflect what's in the remote, checkouts seem to be behaving in strange ways.  In that case you may need to "reset your remote".  This is also a very handy way of insuring that you don't have to type the URL when you want to push, pull, fetch, etc.

*Adam-Gresh-MBP-2:FRC-3932 agresh$ git remote -v*<br>
*origin	git@github.com:daniel-ruess/FRC-3932.git (fetch)*<br>
*origin	git@github.com:daniel-ruess/FRC-3932.git (push)*<br> 
*Adam-Gresh-MBP-2:FRC-3932 agresh$ ls* <br>
*Adam-Gresh-MBP-2:FRC-3932 agresh$ git remote rm origin* <br>
*Adam-Gresh-MBP-2:FRC-3932 agresh$ git remote add origin https://adamzg@github.com/daniel-ruess/FRC-3932/* <br>
*Adam-Gresh-MBP-2:FRC-3932 agresh$ git remote -v* <br>
*origin	https://adamzg@github.com/daniel-ruess/FRC-3932/ (fetch)* <br>
*origin	https://adamzg@github.com/daniel-ruess/FRC-3932/ (push)* <br>

Configuration:  <br>
*git config --local --list* <br>
*core.repositoryformatversion=0* <br>
*core.filemode=false* <br>
*.* <br>
*.* <br>
*.* <br>
*core.hidedotfiles=dotGitOnly* <br>
*remote.origin.url=https://adamzg@github.com/daniel-ruess/FRC-3932/* <br>
*remote.origin.fetch=+refs/heads/*:refs/remotes/origin/** <br>
*user.name=Adam Gresh* <br>

Global Configuration:  <br>
*git config --list*