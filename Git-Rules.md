# Completing and Merging a Code Task

To make submitting and merging code easier and more organized, here is a quick guide on how to set up your task with the repo. 

This page is copied over from the [rsx-rover](https://github.com/rsx-utoronto/rsx-rover/wiki/Completing-a-Task) repo (ros1).

## Step 1: Creating your branch

To get started, go to your local repo on your computer (or docker container) and make sure it is up to date with master

```
cd <location of repo> 
git checkout main (if not already in main)
git pull 
```

Now we create a branch for the new task

```
git checkout -b <name_of_task> 
```

This will bring you into your development branch.
## Step 2: Development

Now that you have your branch set up, you can develop. Any changes you make in this branch will be separate from master. It is good to regularly push your code. On your first push

```
git add <your modified files> 
git commit -m "<your message>"
git push -u origin <name of branch> 
```

On subsequent pushes, just using `git push` as the final command will suffice.

Note: Remember to keep progress on your task up to date on Github Projects as well!

## Step 3: Preparing for a pull request

Once you have finished your code and think it is ready for review, you can create a pull request. But first, you must merge any changes to main into your branch in case any new code was added to main since you created your branch. After you have committed all your files,

```
git checkout main
git pull
git checkout <your branch>
git rebase origin/main
```

There may be some conflicts. Use the built-in VScode conflict resolving interface to fix any of these issues (make sure you keep any new changes to master that are not modified by your code and you keep all of your changes)

Once the conflicts are all resolved, you can add and commit all the modifications and do a final push:

```
git commit <all files> 
git push 
```
You can also do this in VSCode! Now you can create a pull request.

## Step 4: Creating a pull request

At the top of this page, you will see a pull requests tab

![197295467-4f15310a-d9ad-40cb-8026-014f38dcd6cc](https://github.com/user-attachments/assets/0826210d-8433-42d0-8af6-18c40d48b1c6)

Go to this tab and click "New Pull Request"

![197295689-d0690046-1cee-4b65-919d-cb42fa666d82](https://github.com/user-attachments/assets/4ddf67b2-e7ad-490f-be58-327d23d71ebe)

Now select the branch you'd like to merge into master for the "compare" branch

![197295730-a4f437c7-894a-496a-a74d-41090003bfb8](https://github.com/user-attachments/assets/2ddd93ce-4cbe-4628-bfbb-3f5ad9edc0e3)

Now you can write a description of the change you made and what they do in your pull request. Try to cover these major topics:

* What does this change do?
* What component is this related to? (sensors, autonomy, platform etc.)
* What other components does this change affect?
* Is this change competition related or for general rover functionality?
* What will be required to revert it? (Remove the files, revert to an old version of a file, etc.)
* Any other comments you feel are important

**Additionally, make sure to update your unit tests, and make sure the CI passes! If it doesn't, it may be a sign you broke someone else's code with your push.**

## Step 5: Review and Changes

After the PR has been submitted, one of the leads will review your code and make any comments/request any necessary changes. In the future, we will also have a CI/CD pipeline to improve the integration of new code.

Any changes will be added to the PR when you push new changes to your branch, as usual. After the changes have been approved, your branch will be merged into the main repo and your development branch will be deleted.

# .gitignore

You **DO** **NOT** need to **PUSH EVERYTHING** in your local instance of the repository. Your development environment will generate files required to build and run your code. For example, python will generate a `__pycache__` folder which does not need to be pushed as python will generate that folder on any computer. Therefore you do not need to push it as it makes the repo more unorganized and takes up unnecessary space. Another example would be the binaries generated after you compile C files — those do not need to be pushed.

The take away should be you only push files required to build and run your code. You should NOT push the built files. The `.gitignore` file comes in very handy for this so you don't accidentally push something you don't want too. The `.gitignore` contains files and filepaths that git will not track. In the old ROS1 repo, the `.gitignore` file looked like this:

```
.vscode
bryan-docker
rover/autonomy/tests/lidar.bag
rover/autonomy/tests/icsens-visual-inertial-lidar-dataset-1.bag
*.pyc
*.pyo
__pycache__/
rover/arm/scripts/__pycache__/
scripts/GUI/tile_cache/
genie_pics/
science_data/
```