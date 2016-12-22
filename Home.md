Welcome to the wtest wiki!
echo "# wtest" >> README.md
1. git init

2. git add README.md

3. git commit -m "first commit"

4. git remote add origin git@github.com:wdingbox/wtest.git

5. git push -u origin master

…or push an existing repository from the command line

1. git remote add origin git@github.com:wdingbox/wtest.git

2. git push -u origin master

…or import code from another repository
You can initialize this repository with code from a Subversion, Mercurial, or TFS project.

... using clone:

1. git clone git@github.com:wdingbox/wtest.git clonedir

2. cd clonedir

3. git branch ttt

4. git checkout ttt

5. (modify)

6. git add *

7. git commit -a -m "modify"

6. git checkout master

7. git merge ttt

8. git push
