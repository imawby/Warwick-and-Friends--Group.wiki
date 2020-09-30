As new versions of the various Pandora repositories are released, the PandoraPFA metadata package needs to be updated to reflect the changes. The process for updating and tagging the metadata package is a little different as compared to the other repositories.

The principle reason for this is that we want the master branch to always reflect the latest version of any relevant Pandora repository, but if a specific version of the metadata repository is requested, then a specific, consistent set of Pandora repository versions should be linked. As a result, the master branch should always retain repository version information in the CMakeLists.txt file of the form

```
set(PandoraSDK_version "origin/master")
set(PandoraMonitoring_version "origin/master")
set(LArContent_version "origin/master")
set(LCContent_version "origin/master")
set(ExampleContent_version "origin/master")
set(Eigen3_version "3.3.5")
```

while a specific tag would have the form (based on PandoraPFA v03-17-01)

```
set(PandoraSDK_version "v03-04-01")
set(PandoraMonitoring_version "v03-05-00")
set(LArContent_version "v03_20_00")
set(LCContent_version "v03-01-06")
set(ExampleContent_version "v03-01-00")
set(Eigen3_version "3.3.5")
```

## Updating the master branch

The following guidance assumes you've checked out the PandoraPFA repository directly from the github.com/PandoraPFA rather than a fork and also assumes that you know which parts of the various files are relevant (seems likely if you're reading this). The first step in updating PandoraPFA versioning is to update the CMakeLists.txt and ChangeLog.txt files on the master branch. Be sure that you have the latest changes from the remote repository, either by setting up a new clone, or using `git pull` from the master branch in your working copy.

Now you should edit the CMakeLists.txt file to update the PandoraPFA version to whichever version is deemed appropriate to reflect the changes being introduced:

```
set(${PROJECT_NAME}_VERSION_MAJOR 03)
set(${PROJECT_NAME}_VERSION_MINOR 17)
set(${PROJECT_NAME}_VERSION_PATCH 00)
```

Next add a new section to the ChangeLog.txt to specify the various repository versions that apply to this update (be sure to maintain consistent formatting, and watch the underscores in the LArContent version - it's a LArSoft thing):

```
--------------------------------------------------------------------------------------------------------------------------------------------
TAG v03-17-00
--------------------------------------------------------------------------------------------------------------------------------------------
PandoraSDK: v03-04-01
PandoraMonitoring: v03-05-00
LArContent: v03_20_00
LCContent: v03-01-06
ExampleContent: v03-01-00

```

You can now commit and push these changes to the remote repository and move on to the tagging (**remember, this isn't the standard tagging procedure for other repositories**).

## Tagging

To tag the new version of PandoraPFA