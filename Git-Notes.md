…or create a new repository on the command line
 echo "# spring-cloud-config-server-repo" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M master
git remote add origin https://github.com/spokhyan/spring-cloud-config-server-repo.git
git push -u origin master



…or push an existing repository from the command line
 git remote add origin https://github.com/spokhyan/spring-cloud-config-server-repo.git
git branch -M master
git push -u origin master


For setting up to new computer, follow these steps -

create a folder for config repo files such as "config-server-repo"
if this folder was created as part of cloning ed-demo repo then run rm *.* to remove all untracked files.
git init ( this will create master branch by default)
git remote add origin https://github.com/spokhyan/spring-cloud-config-server-repo.git
if github creates main branch as default instead of master, run below command
git branch -M master
git pull origin master