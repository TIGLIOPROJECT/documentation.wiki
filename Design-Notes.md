## Original Design Notes
* AIO will enter EpiDoc text, possibly with Leiden+ via its interface for data entry 
    * would be nice for this to be a standalone tool that can be reused
      * this will be a service which then people can just add. for example could be added to wikibase.
      * this will include the possibility to link annotations as in [Recogito](http://pelagios.org/recogito/?collection=greek+tradition), [GapVis](http://www.perseids.org/sites/joth/#book/urn:cts:pdlrefwk:viaf88890045.003.perseus-eng1), [pundit](thepund.it)
    * e.g. we would like a Leiden+ input form for creating a new transcription/translation that can post to Perseids (see example client-side apps at https://github.com/PerseusDL/perseids-client-apps)
* AIO will expose/export this text into a full valid EpiDoc file with metadata for Perseids and IDEs. 
* New and edited translations will then be approved by the AIO board in Perseids and be submitted to EAGLE mediawiki and sent back to AIO (which might or not accept eventual changes)
    * may require a change to EAGLE/Perseids integration -- Perseids currently transforms EpiDoc to plain text before sending to EAGLE. Maybe push this transform to EAGLE instead? Or include include to XML from Perseids
* For reference: [Current Eagle/Perseids Workflow](https://www.gliffy.com/go/publish/5738236)

## Refined design

![](http://www.gliffy.com/go/publish/image/8581889/L.png)

### Alternatives/Nice to have
Option 1: immediate response on create_from_agent request, with ability to notify asynchronously if it fails

## Identifiers
  * CTS URNs for inscriptions?
    * e.g. scheme we use for EAGLE is urn:cts:pdlepi:eagle.tm12345.perseids-translation-1
      * urn:cts:namespace:textgroup.work.version
      * we use project for textgroup
    * Don't have TM IDs for all the inscriptions
      * but could use IDES ids
      * If we use IDES ids should use for all, not both TM and IDES
      * may come up with a CTS URN syntax for IDES
      * for EAGLE/Perseids integration we will possibly stick with the TM Identifier for those inscriptions which have one. might use IDEs identifier for those who don't have a TM id?
         * the possibility to add new translation also for texts which do not have a tm id via perseids is very tempting.
            * are there ides ids for the eagle texts?
            * do we need to enter them in the eagle wikibase? (I guess yes, as for TM ids now)
            * how does it work when eventually there are both a TMid and an IDEs?
      * one output might be a recommendation for other projects on how to use CTS URNs for integration
      * need a recommendation decided upon for this project before July 22 meeting (Hugh and Bridget)
   
  * CITE URNs for images?
    * CITE collections provide the advantage of being able to CITE down to the ROI 
    * HTTP URIs have mechanisms for this too
    * so if we support both, we would need to handle multiple ROI systems?
    * who will manage the collections (whether CITE or other?)
        * IDES wants to do this
        * Bridget will share Imgcollect status, etc. with Hugh in case its helpful
Resolver
  * IDES provides this
    * but doesn't currently support CTS or CITE Urns
which means that asking for IG I3 3 one gets phi ids, seg, claros, etc.

is it confusing to have alternative IDEs or TM ids? 


It is currently possible to get the texts stored in the EAGLE project backend via the API calling the TM number.
`http://search.eagle.research-infrastructures.eu/solr/EMF-index-cleaned/select?q=entitytype:documental AND tmid:"199995"`
this will return the data including the text as printed, in html, in EpiDoc. 
