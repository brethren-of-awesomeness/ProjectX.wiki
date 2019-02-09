Git is both the simplest thing and the hardest thing to do at the same time. It's hard to explain, but easy to use. Git can be used through various GUIs, however, standard practice uses git through the command line interface (CLI) or shell. For windows that is cmd, for linux and mac its terminal. In order to use the commands listed in this guide, we assume you have a shell open and are located either in your local project file or the location where you want to store your local project files.

#### Repositories
A repository, or repo, is a code bank. Code is stored online on a server somewhere in github-land. It's purpose is to hold code and control users access all while providing convenient ways to keep users on the same page while working on various segments of the same project. You can imagine the code existing in two places, in two different repos. The remote repository is hosted online. This is what everybody updates their code with. Code on your machine, or your local repository, will not automatically keep up-to-date with code in the remote repo. This is done manually. The command (assuming git is installed in your machine, you have a command prompt open, and it is somewhere in your local repo) to _pull_ the files down is `git pull`. This will contact the remote repo, compare your files, and download the new files. If you have not yet cloned the repo, or you don't know anything about creating a repo, the next section should answer that.

#### Initializing your Repository
When you start a project, there are two ways to initialize a repository. One, you initialize on your local machine. We won't use that here, but for reference, the command is `git init`. The other way is to _clone_ an existing repository. This is what we will do in this project. The command we use is `git clone <url>` or for this particular project `git clone https://github.com/brethren-of-awesomeness/ProjectX.git`. This url can be found at the main github page under the green dropdown of Clone or Download. Doing this command:
1. Creates a new folder (for this project it will be called ProjectX.
2. Downloads a copy of the repository.
3. Some other magic actions that deal with initialization and pushing code back up.

#### Your Local Repository
Your local repo is the root project folder on your machine and everything in it. _Pushing_ work up to the remote repo is a bit trickier than pulling it down (note and remember the words _push_ and _pull_). Your local repo has a couple different areas. First, just because a file exists somewhere in the root project folder doesn't exactly mean it's part of the repo. If it was part of what you pulled from your `git pull`, then yes, it is part of the repository. However, if you create a new file/add artwork, sound files, etc. in the root folder, these files aren't tracked. They have to be _added_ to the repo. This, if you didn't guess is done by `git add <filename>` or `git add .` for everything. Sometimes files are generated when you make your repo work that you don't want to push up the the repo (because it would take too much space). This is put in a file called ".gitignore". Everything in that file will not be added when you use `git add .`

Once you have added files to your local repo, you probably want to verify the _status_ of these files (that they are in your repo). In order to do that you use the command `git status`, which is one of the handiest command. Memorize this one, it will be used more than most. It will give you the status on files in your repo. Not absolutely every file, as eventually there could be hundreds or even thousands of files in the repo. But it will give you a list of _untracked_ files (files yet to be _added_) and modified files files that have been _staged_. Note: files that have been modified since the pull need to be re-added in order to change them in the remote repo. In short, `git add` anything new that you want to push up to the remote.

Next is the _commit_. A commit is more solid. When you commit code you are essentially saying "This code is how I want it, and it is ready to go up to the remote repo". Along with a commit comes a short message spelling out what you changed in the commit. Say I want to add a bunch of art work to the repo because we are ready for sprite work. I would `git pull` to make sure I had the most recent code, create a subfolder within the repo folder called "artwork" (or something of the like), and move the images from where I had them before to the "artwork" folder. They are now ready to be staged. I would then `git add ./artwork/*` which says add everything in the artwork folder. Then, i would _commit_ like this: `git commit -m "Added artwork file and sprite images in them."` The -m specifies the message you commit with your code changes. Always remember to add a message. If not, it will open your default text editor and you will type a message there and save.

Once commited, your basically set. The final step is an easy `git push` which will push your commit up to the remote repository, so when someone else pulls, they will now pull your changes.

Well, good sir, what happens if John and Dave both pull at the same time, change the same code, and both push. What then, good sir? Well, good sir has an answer for you. It is called a merge conflict, and it is hell on earth. Well it's not that bad, but it does suck. Basically it asks you to go line by line and ask which one you want to keep. Don't let this happen, but if you do, it's okay, it's just a pain to fix. Contact Kyle or google the crap out of it. Merge conflicts have led to more than one firing, I'm sure. However, a good point raised, this is why we frequently use *branches* to keep code separated.

#### Branches
Branches are the convenient way to work on different parts of code at the same time. In general the flow of a git project works with features. For this game, say, someone may be working on character movement and abilities while someone else is working on enemy reaction. These pieces of logic will exist in entirely different places of the code structure. They are also different _features_, and therefore live on different branches. When the code for the feature is finished it is merged back to its original branch. A main file may be modified slightly to import your added logic and call your functions, but in most cases features will not modify the _same line of code_. Merge conflicts happen not when the same files are modified, but when the same line within the same file is modified.

In the git structure we will use, there are a few rules to consider: 

First, is that nothing is merged when it doesn't work. If you have a feature, until it works on your machine you do not merge it. You can push it, pull it, do whatever on your branch, but while it is not working, it is not a part of it's bigger piece.

Second, master is sacred. The master branch should hardly ever be used to push and pull code, any only fully functioning, well tested code should be part of it. It has been used for learning purposes thus far, and considering at that point we were not far in the project it didn't matter, but once work is split up, master is sacred and must not be touched by one individual alone. 

Develop is pulled from master and is the medium between work and working. Feature branches are made from develop. It's the central hub in our train station of creation. Everything (save master) is branched from and merged back to develop. Anything merged back to develop should be working in it's own right. If I were working on a feature for a meteor storm, and I implemented a mage spell with all animation, math, timing, etc, I would test it, make sure it damaged correctly, animated correctly, I couldn't move if I'm supposed to be channeling, etc. If everything works, it is merged up. If we later find that the game breaks if that mage is damaged mid spell, a bug-fix branch can be created to mend the problem.

Feature branches should be made somewhat frequently, but should never target the same pieces of code. We will try our best to log tasks to keep us on track, but if any current feature branches seem like they will be coding the same thing you are, raise the issue during a meeting.

Git instructions for branches are:
* `git checkout -b <name>` This will create a new branch called <name>. A good name is something like `feature_inventory_art`. Be verbose as `art` says some about what it's doing, but isn't specific as to feature or bug, doesn't specify what art, and could potentially lock people out from working on any other art at the time to avoid any merge conflicts. NOTE: the first time you push, the branch will not exist in the remote repo, so you will need to put it there. The command to do that, and to make your pushes push to that branch is `git push --set-upstream origin <name>`.
* `git branch` This will see what branch you are currently on as well as what branches are available on your machine.
* `git checkout <name>` This change your local repo to match the branch <name>, i.e. you have checked that branch out, hiding new files, adding others that only exist in that repo.
* `git merge <name>` This will merge branch <name> to it's parent directory and must be done from the parent directory. 
* `git branch -d <name>` This will remove the branch <name>. This is done when the feature is complete and has been merged.

For example, the full life of a branch "feaure_specific_thing", the command order would be:
1. `git checkout -b feature_specific_thing` 
2. Modify/Add files 
3. git add / commit 
4. `git push --set-upstream origin feature_specific_thing` 
5. `git branch develop` 
6. `git merge feature_specific_thing` 
7. `git branch -d feature_specific_thing`

#### Quick-Start Guide
In order to get this repo on your machine make sure you have git installed. To verify this type `git --version` and some version info will print. Otherwise git is not properly set up on your machine. Contact Kyle or Cam for troubleshooting, as this probably has to do with your local filepath. If git is properly installed, we can follow this guide to get started, and make your first change to the remote repository. Make sure your current working directory is where you want to store your files. For example, I open cmd and I see I am in directory C:/Users/Kyle, but I want these files to exist in My Documents. I would type cd `./Documents` for change directory [currentpath]/Documents. I am then located in C:/Users/Kyle/Documents and I am ready to start this process.
1. `git clone` This will download and install the repo to your local machine and do a lot of initialization on the repo.
2. `git checkout develop` Move to the develop branch so we don't pollute Master.
3. Modify or add files. Modify new.txt, as it's only purpose is literally to teach people about git. It will be removed at some point.
4. `git add .` or `git add new.txt` This will stage your files and prepare them to be commited.
5. `git commit -m "{your message}"` This creates a commit and prepares it to be pushed up to the remote repository.
6. `git push` This sends your code up to the remote repository where it can now be accessed and used by others.

*Special note about `git push`. Errors or warnings may come up.
1. No configured push destination. To solve: `git remote add origin <url>` where url is the git repository url as explained in Initializing your Repository.
2. No configured username and email. This one is just a warning, but annoying nonetheless. To get rid of it (you should probably do this anyway)
* `git config --global user.name <Your username>`
* `git config --global user.email <your email>`