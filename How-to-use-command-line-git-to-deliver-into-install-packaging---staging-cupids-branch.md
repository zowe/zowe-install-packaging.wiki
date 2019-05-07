Install git client - A good site to start from is https://www.atlassian.com/git/tutorials/install-git

Once git is installed you should be able to type   
```git --version```   
and see the version of the client you have on your PC/Mac.

The next step is to clone the ```github.com/zowe/install-packaging``` repository onto your local file system

CD to a folder where you want to clone the repository into, e.g.
```cd /Users/Joe/zowe/repos```

Clone the git repository issuing the command  
```git clone git@github.com:zowe/zowe-install-packaging.git```  

When this has occurred you will have created a directory ```zowe-install-packaging``` on your local file system.  CD into this.

```git branch```   
will show the branch you are working with. By default this will be master.   
Switch to the stagings/cupids branch by issuing
```git checkout stagings/cupids```  
and issue 
```git branch```   
to confirm the switch has occurred.
```git pull```    

When delivering changes back they should not be put directly into ```staging/cupids``` as this is the effective trunk for the cupids work, so a new branch should be created locally, e.g   
```git checkout -b Joe_Cupids```   
Any changes that you make with your local files in zowe-install-packaging directory will be held locally on your PC.  To get these set back to the github.com/zowe repository you should do a ```git push```.   The first time you do this you will need to name the remote repository
```git push --set-upstream origin Joe_Cupids```
