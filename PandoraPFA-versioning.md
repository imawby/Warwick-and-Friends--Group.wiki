## TLDR
**Only intended for people that just need a reminder.**

```
# Update versions for LArReco, LArPython and LArMachineLearningData
# On an up-to-date master branch of PandoraPFA
# Update the PandoraPFA version in CMakeLists.txt and update ChangeLog.txt.
git add CMakeLists.txt ChangeLog.txt
git commit -m "Update version and ChangeLog"
git push origin master
git switch -c dummy
# Update Pandora repository versions in CMakeLists.txt to specific versions
git add CMakeLists.txt
git commit -m "Update dependencies"
git tag -a vAB-CD-EF -m "vAB-CD-EF"
git push --tags origin
git branch -D dummy
```

***

## The long version
As new versions of the various Pandora repositories are released, the PandoraPFA metadata package needs to be updated to reflect the changes. The process for updating and tagging the metadata package is a little different as compared to the other repositories.

The principle reason for this is that we want the master branch to always reflect the latest version of any relevant Pandora repository, but if a specific version of the metadata repository is requested, then a specific, consistent set of Pandora repository versions should be linked. As a result, the master branch should always retain repository version information in the CMakeLists.txt file of the form

```
set(PANDORA_SDK_VERSION "origin/master")
set(PANDORA_MONITORING_VERSION "origin/master")
set(LAR_CONTENT_VERSION "origin/master")
set(EIGEN3_VERSION "3.4.0")
```

while a specific tag would have the form (based on PandoraPFA v05-02-00)

```
set(PANDORA_SDK_VERSION "v05-00-00")
set(PANDORA_MONITORING_VERSION "v05-00-00")
set(LAR_CONTENT_VERSION "v05_02_01")
set(EIGEN3_VERSION "3.4.0")
```

## Prerequisites

Before we actually update PandoraPFA, you want to ensure all other repositories are at there relevant versions. Typically, an update to LArContent is what drives the need for a new tag, and determines what that tag will be. For consistency, you should tag the LArPython, LArMachineLearningData and LArReco repositories in the same way. For LArPython and LArMachineLearningData, it's not uncommon for there to be no new commits on these repositories. That's fine, just add the new tag to the most recent commit. E.g.

```
git tag -a vAB-CD-EF -m "vAB-CD-EF"
git push --tags origin
```

For LArReco, you should update the `CMakeLists.txt` to reflect the LArContent dependency. The relevant lines are of the form:

```
project(LArReco VERSION 05.02.01 LANGUAGES CXX)
...
if (NOT TARGET PandoraPFA::LArContent)
    find_package(LArContent 05.02.01 REQUIRED)
endif()
if(PANDORA_LIBTORCH)
    find_package(LArDLContent 05.02.01 REQUIRED)
endif()
```

Update the version numbers as appropriate, commit the update, tag and push:

```
git add CMakeLists.txt
git commit -m "Update for LArContent vXX.YY.ZZ"
git tag -a vXX-YY-ZZ -m "vXX-YY-ZZ"
git push --follow-tags origin master
```

Now you're ready to update PandoraPFA.

## Updating the master branch

The following guidance assumes you've checked out the PandoraPFA repository directly from the github.com/PandoraPFA rather than a fork and also assumes that you know which parts of the various files are relevant (seems likely if you're reading this). The first step in updating PandoraPFA versioning is to update the CMakeLists.txt and ChangeLog.txt files on the master branch. Be sure that you have the latest changes from the remote repository, either by setting up a new clone, or using `git pull` from the master branch in your working copy.

Now you should edit the CMakeLists.txt file to update the PandoraPFA version to whichever version is deemed appropriate to reflect the changes being introduced:

```
project(PandoraPFA VERSION 05.02.00 LANGUAGES CXX)
```

Next add a new section to the ChangeLog.txt to specify the various repository versions that apply to this update (be sure to maintain consistent formatting, and watch the underscores in the LArContent version - it's a LArSoft thing):

```
--------------------------------------------------------------------------------------------------------------------------------------------
TAG v05-02-01
--------------------------------------------------------------------------------------------------------------------------------------------
PandoraSDK: v05-00-00
PandoraMonitoring: v05-00-00
LArContent: v05_02_01
LCContent: v03-02-00
```

You can now commit and push these changes to the remote repository and move on to the tagging (**remember, this isn't the standard tagging procedure for other repositories**).

## Tagging

To tag the new version of PandoraPFA, you'll want to create a new branch from your latest commit. It doesn't really matter what you call this branch, because the branch itself **will not be pushed**. For this explanation we'll use:

```
git switch -c dummy
```

Now we need to update the CMakeLists.txt file to reflect specific Pandora repository versions. Where previously all of the Pandora repositories specified origin/master, you should update them to reflect the versions specified in the ChangeLog. For example (again, note the underscores in LArContent):

```
set(PANDORA_SDK_VERSION "v05-00-00")
set(PANDORA_MONITORING_VERSION "v05-00-00")
set(LAR_CONTENT_VERSION "v05_02_01")
set(EIGEN3_VERSION "3.4.0")
```

With those changes made, you can commit the changes on this new branch, but **don't push**. Instead, we want to tag this new commit with the appropriate PandoraPFA version, in this case v05-02-01:

```
git tag -a v05-02-01 -m "v05-02-01"
```

You can check that the commit is correctly tagged using:

```
git log --decorate --oneline --graph
```

and look for the appropriate tag appearing next to your most recent commit (you could also run a git diff against the previous tag to ensure all of the changes look correct). If you're happy, you can run

```
git push --tags origin
```

and that tag will now be pushed to the remote repo, without the branch, leaving the master branch pointing at the origin/master branches for the other repositories. Finally, if you might continue to make use of this workspace, you can delete the dummy branch:

```
git branch -D dummy
```

All done!