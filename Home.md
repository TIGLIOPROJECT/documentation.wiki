What we will do
* An interface to enter translations in AIO in Leiden+, which will be also a standalone javascript library which can be reused by any other project
* an enlargement of the encoding guidance and conversion capabilities of Leiden+ to epidoc for translations (added supplied, lb, gap, notes with attributes)
* recommendation on [how to mark up translations](https://github.com/TIGLIOPROJECT/documentation/wiki/translations-markup) for the EpiDoc guidelines
* An export of AIO in EpiDoc to Perseids which prepares items for ingestion in the EAGLE wiki. In this way the flow of data and the process of vetting and ingestion is triggered from the source of the translation and embedded into the system. on release of the data AIO (and so any future project) pushes the new and edited files to Perseids where the EAGLE board vets them before submitting them to the Eagle Media Wiki. before submission Perseids check the existence of the item with the idest identifier and a new translation creates a new item, an edited one adds the new translation to the corresponding property.  
* improve the integration of the EAGLE wiki with Perseids: users will be able to enter translations for any inscriptions and even a new translation from scratch. With idest identifiers there will be a fallback for inscriptions without a TM id.  users will be able to edit or add via perseids any translation, if a tmid or idest exist. there will also be a botton with a selector to allow to add a new translation with a specific new language, thus covering all possibilities for the eagle mediwiki user. [What is currently used to update the EAGLE MediaWiki](https://github.com/EAGLE-BPN/eagle-wiki)
* recommendations on schemes for identifying translations and images of inscriptions based on tm ids and ides ids
[see design notes](https://github.com/TIGLIOPROJECT/documentation/wiki/Design-Notes)
* describe a draft sustainable workflow for the connection of new translations and images to existing online content
[general workflow notes](https://github.com/TIGLIOPROJECT/documentation/wiki/Workflow-Notes)


AIO/Perseids/Eagle Sequence
![](http://www.gliffy.com/go/publish/image/8581889/L.png)
