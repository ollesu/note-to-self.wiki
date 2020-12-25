Some commands I tend to use whenever I inevitably mess up git or need to do something quickly. 

## Git

Index refers to the staging area. 

Working tree is a directory you are working in. 

Head is a pointer to the last commit of your branch. 


`git reset --soft HEAD~1` when I want to remove the last commit I did locally (happens often enough for some reason). I like this command because `--soft`  keeps the changes in my local directory but removes the wrong commit. `--hard` would remove the changes entirely from the tree. Use `--mixed` to undo the commit as well as unstage it. 

`git rebase -i <branch-name>~<number of last commits> <branch-name>` - I use it when I want to clean up my remote/local branch. Brings up an interactive mode, `pick` one commit and `squash` for others I want to merge. Be careful if this rewrites remote history!! (use `git push -f` in such case). 

From a quick google, it seems that `git rebase` allows to maintain commits' authors whereas `git reset` overwrites them. 
 
`git commit --allow-empty -m "text here"` - at my previous job, I sometimes needed to commit empty commits to trigger/test our CI/CD pipeline. 


### Command line

`grep -c ^ <filename>` - count lines in a file. 

`head <filename>` or `head -5 <filename>` show me first (by default) 10 or 5 lines of a file that I can't bother opening. `tail` does the same but for the last lines of a file. I only had to do it one time but doing `head -c <number>` will output the first _n_ of bytes!


 

