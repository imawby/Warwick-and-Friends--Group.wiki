In progress...

LArSoft has its own dependency specification making use of the product_deps file in the ups folder of Pandora repositories. We **never** update these, but when we issue releases, and also, particularly for LArPandora, when changes are made upstream in LArSoft repositories, it's necessary to ensure that the master branch of Pandora's repository syncs up with LArSoft's develop branches.

* Pandora repositories:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LArContent: https://github.com/PandoraPFA/LArContent.git

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LArPandora: https://github.com/PandoraPFA/larpandora.git

* LArSoft repositories:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LArContent: https://github.com/LArSoft/larpandoracontent.git

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LArPandora: https://github.com/LArSoft/larpandora.git

**It is extremely important that the repository histories remain in sync, or we'll be storing up maintenance headaches.** As such, after each release, and at regular periods outside of releases, we should ensure that the repositories agree. If this is maintained correctly, it's a straight forward procedure.

The example below is for LArContent, but the same procedure applies for LArPandora.