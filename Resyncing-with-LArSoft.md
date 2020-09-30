## TLDR
**Only intended for people that just need a reminder.**

```
git clone https://github.com/PandoraPFA/LArContent.git
cd LArContent
git remote add upstream https://github.com/LArSoft/larpandoracontent.git
git fetch upstream --all
git pull upstream/develop
git push origin master
```

***

## The long version
LArSoft has its own dependency specification making use of the product_deps file in the ups folder of Pandora repositories. We **never** update these, but when we issue releases, and also, particularly for LArPandora, when changes are made upstream in LArSoft repositories, it's necessary to ensure that the master branch of Pandora's repository syncs up with LArSoft's develop branches (essentially bringing in these dependency updates - occasionally there may be more substantive changes).

* Pandora repositories:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LArContent: https://github.com/PandoraPFA/LArContent.git

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LArPandora: https://github.com/PandoraPFA/larpandora.git

* LArSoft repositories:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LArContent: https://github.com/LArSoft/larpandoracontent.git

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LArPandora: https://github.com/LArSoft/larpandora.git

**It is extremely important that the repository histories remain in sync, or we'll be storing up maintenance headaches.**

As such, after each release, and at regular periods outside of releases, we should ensure that the repositories agree. Essentially, it is the responsibility of the Pandora team to ensure that our repositories match the LArSoft repositories. If this is maintained correctly, it's a straight forward procedure (and the following assumes resyncs have been performed regularly).

The example below is for LArContent, but the same procedure applies for LArPandora.

Clone Pandora's LArContent repository to ensure you have the latest, clean version of LArContent and cd into the LArContent directory:

```
git clone https://github.com/PandoraPFA/LArContent.git
cd LArContent
```

Next you need to specify the upstream repository (LArSoft's):

```
git remote add upstream https://github.com/LArSoft/larpandoracontent.git
```

Check that origin and upstream are what you expect:

```
git remote -v
```

should yield

```
origin	https://github.com/PandoraPFA/LArContent.git (fetch)
origin	https://github.com/PandoraPFA/LArContent.git (push)
upstream	https://github.com/LArSoft/larpandoracontent.git (fetch)
upstream	https://github.com/LArSoft/larpandoracontent.git (push)
```

Now execute a fetch from the upstream repository to ensure you have all of the latest changes from upstream branches:

```
git fetch upstream --all
```

Then you can pull the changes from the develop branch in the upstream repository into your local master branch.

```
git pull upstream/develop
```

If you run

```
git log --decorate --oneline --graph
```

you should now see a clean, up-to-date commit history that mirrors that in the LArSoft repository. Assuming that is the case (if not, good luck), you can push the changes to the Pandora repository:

```
git push origin master
```

All done!