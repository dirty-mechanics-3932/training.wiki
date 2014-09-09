Git versions are points in time snapshots of the code.



========
Typical workflow once you have a cloned repository
========
Add new files that you created and commit new files and changes to local repository:     
*git add **     
*git commit -a -m "I updated the code to...so that the robot can..."*     

...-a signifies "add new files", -m means messsage.

Push the files to the remote repository (from default (origin) to remote (master)):    
*git push -u origin remote*    

...origin means the "origin of the cloned repository".  If you've cloned the repository from github then github is the "origin" and your repository on your machine is a "remote" repository, as in, not the origin of the repository.  The -u means set up tracking on this branch between the origin and the remote.  For more on the push command see [this article](https://help.github.com/articles/pushing-to-a-remote).

Fetch changes from the remote (master) to the local repository and update working copy to latest revision:   
*git fetch*   
*git pull*   

Sometimes you might need to deploy some older code to the robot.  That requires [checking](http://git-scm.com/book/en/Git-Branching-Branch-Management) and [creating branches](http://stackoverflow.com/questions/2816715/branch-from-a-previous-commit-using-git).  Once you have created the branch you can [push it to the repository](https://help.github.com/articles/pushing-to-a-remote)...(more to come)  
*git log*  
*git branch the_branch sha1-of-commit*  
*git branch*  
*git push origin the_branch*  

Where <sha1-of-commit> is the commit that you want to branch from, "the_branch" is the named branch you want to create and push to the origin.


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
*git config --list* <br>

Sometimes you want to know how your files came to be in the state they are in.  You can use...<br>
*git log --all --graph*<br>
*gitk --all*<br>
git log is a text based tree, gitk is a gui tool.



=====
Strange Things
=====


Your friend created a local branch and called it testbot.  They push it to git hub.  Now your friend wants you to work on something so you do a clone and pull their branch from git hub.  You start working and commit some changes to your repository.  Your friend makes some updates and then pushes their changes up to github.  Now you want to get your branch caught up.

Well, here is the strange thing.  Because you've both made changes even though your branches are named the same thing and have a common ancestor they aren't really the same branch anymore.  If you  just pull "testbot" from the remote you won't actually get their changes into your branch.  You need to [fetch from the remote](https://help.github.com/articles/fork-a-repo)...<br>
*Adam-Gresh-MBP-2:FRC-3932 agresh$ git fetch origin*<br>
*remote: Counting objects: 11, done.*<br>
*remote: Compressing objects: 100% (9/9), done.*<br>
*remote: Total 11 (delta 0), reused 10 (delta 0)*<br>
*Unpacking objects: 100% (11/11), done.*<br>
*From https://github.com/daniel-ruess/FRC-3932*<br>
*   22333ab..3a6a5cc  testbot    -> origin/testbot*<br>

*git merge origin/testbot* <br>
...in order to get caught up.

Things don't always go right when you do this.  You might find...<br>
*Adam-Gresh-MBP-2:FRC-3932 agresh$ git merge origin/testbot* <br>
*Auto-merging src/org/dirtymechanics/frc/component/arm/Boom.java* <br>
*Auto-merging src/org/dirtymechanics/frc/Woolly.java* <br>
*CONFLICT (content): Merge conflict in src/org/dirtymechanics/frc/Woolly.java* <br>
*Automatic merge failed; fix conflicts and then commit the result.* <br>

A conflict happens when you've made a change to the same line as your friend.  In that case you need to resolve the merge conflict.  I can't emphasize enough how much easier merging is with a good tool like Beyond Compare (see notes on git and Beyond Compare)...<br>
*Adam-Gresh-MBP-2:FRC-3932 agresh$ git mergetool* <br>
*Merging:* <br>
*src/org/dirtymechanics/frc/Woolly.java* <br>

*Normal merge conflict for 'src/org/dirtymechanics/frc/Woolly.java':* <br>
*  {local}: modified file* <br>
*  {remote}: modified file* <br>
*Hit return to start merge resolution tool (bc3): * <br>

Once you're done merging you need to commit the changes to finish resolving the conflict...

_Adam-Gresh-MBP-2:FRC-3932 agresh$ git status_ <br>
_# On branch testbot_ <br>
_# All conflicts fixed but you are still merging._ <br>
_#   (use "git commit" to conclude merge)_ <br>
_#_ <br>
_# Changes to be committed:_ <br>
_#_ <br>
_#	modified:   src/org/dirtymechanics/frc/Woolly.java_ <br>
_#	modified:   src/org/dirtymechanics/frc/component/arm/Boom.java_ <br>
_#	modified:   src/org/dirtymechanics/frc/component/arm/ScrewDrive.java_ <br>
_#_ <br>
_# Changes not staged for commit:_ <br>
_#   (use "git add <file>..." to update what will be committed)_ <br>
_#   (use "git checkout -- <file>..." to discard changes in working directory)_ <br>
_#_ <br>
_#	modified:   nbproject/project.xml_ <br>
_#_ <br>
_# Untracked files:_ <br>
_#   (use "git add <file>..." to include in what will be committed)_ <br>
_#_ <br>
_#	src/org/dirtymechanics/frc/Woolly.java.orig_ <br>
_Adam-Gresh-MBP-2:FRC-3932 agresh$ git commit -m "merge changes from st. louis into my branch"_ <br>
_[testbot 745cd73] merge changes from st. louis into my branch_ <br>
_Adam-Gresh-MBP-2:FRC-3932 agresh$ _ <br>
