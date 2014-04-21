* Get Beyond Compare here (Version 4 - beta for Mac)...

    http://www.scootersoftware.com/support.php?zz=kb_vcs


* Go to the Beyond Compare menu and select install command line tools.
* Verify that you can start Beyond Compare from the commandline by entering bcompare.
* Add the following 2 configurations to git...

     Adam-Gresh-MBP-2:~ agresh$ git config --global diff.tool bcompare

     Adam-Gresh-MBP-2:~ agresh$ git config --global merge.tool bcompare

...git will now launch beyond compare as it's default diff and merge tool