Some commands I tend to use whenever I inevitably mess up git or need to do something quickly. 

## Git

Index refers to the staging area. 

Working tree is a directory you are working in. 

Head is a pointer to the last commit of your branch. 


`git reset --soft HEAD~1` when I want to remove the last commit I did locally (happens often enough for some reason). I like this command because `--soft`  keeps the changes in my local directory but removes the wrong commit. `--hard` would remove the changes entirely from the tree. Use `--mixed` to undo the commit as well as unstage it. 





