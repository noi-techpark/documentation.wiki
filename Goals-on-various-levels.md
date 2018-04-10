Goals until the end of 2018
===========================

First milestone Hackathon in June
---------------------------------
**High-level Goal**: Give hackers the possibility to play with the mobility and tourism API. Show them only open data without any need of authentication, that implies we need to hide restricted data sources from their view. Hackers need to have a low friction on learning how to use the APIs and how to create an initial application as fast as possible, hence we need tutorials, running showcases (prototypes as open source) and documentation. Finally, they should use a single point of entry to all data sources, the broker should therefore be at least up and running.

**Low-level goals**: 
* Open as many closed-source data providers as possible, that is, get closed data as CC0 if possible
* Implement authentication to hide non-open data sources (two possibilities, first better if enough time left)
  - Complex: Common user/role manager usable for tourism and mobility APIs
  - Faster: User/role managed through SQL usable for mobility APIs only, Tourism gives just a special user/role for all hackers
* Broker v0.1 beta
  - API to get data from the Google Spreadsheet filtered by tags
  - Jenkins: CI, TA and PD pipelines
  - Document it (internally and on the web page)
  - Create a tutorial for it
  - Returns data as JSON-LD (nearly done with Markus, hence feasible)
* API for mobility data
  - Authentication: Filters associated to roles to hide certain measurements from the view, i.e., (station, type, period)
  - We need to define which web-services must be present
  - For each chosen web-service:
    - Implement CI and TA pipelines
    - Implement some simple test cases to be used in pipelines
    - Put it in production
    - Document it
    - Create tutorials for it specifically (or also generic for all of them together)
    - Add documentation, data-source explanations and links to its swagger to the developer web page
    - Add example prototypes (if any) that show its usage in action (screenshots?)
* Prototypes used on the web page
  - Make them open source (if not already)
  - Add documentation and a screenshot eventually
  - Implement their CI and TA pipelines 
  - Put them in production
  - Check if they work without authentication
  - Make it clear that they are just a proof-of-concept (on web page or in a README)
* API for tourism data
  - Special user/role to see only open data sources from tourism
* Create an initial web page for developers with API manuals, and access to all Swaggers running



Backlog without ordering
------------------------

* Continuous Development Framework v0.1 beta
  * Server Deployment pipelines
    - [x] Test server deployment
    - [ ] Production server deployment
    - [x] Nightly builds script for TEST server
  * Continuous integration (CI), test-server archiving (TA) and production deployment (PD)
    - [x] it.bz.opendatahub.bigdataplatform.clients.CI  
    - [ ] it.bz.opendatahub.bigdataplatform.client.TA
    - [x] it.bz.opendatahub.bigdataplatform.core.CI
    - [x] it.bz.opendatahub.bigdataplatform.core.TA
    - [x] it.bz.opendatahub.bigdataplatform.datacollector.airquality.CI
    - [x] it.bz.opendatahub.bigdataplatform.datacollector.airquality.TA
    - [x] it.bz.opendatahub.bigdataplatform.datacollector.emobility.CI
    - [x] it.bz.opendatahub.bigdataplatform.datacollector.emobility.TA
    - [x] it.bz.opendatahub.bigdataplatform.webservice.emobility.CI
    - [x] it.bz.opendatahub.bigdataplatform.webservice.emobility.TA
    - [x] com.idm-suedtirol.gewerbliche-liegenschaften.website.CI
    - [x] com.idm-suedtirol.gewerbliche-liegenschaften.website.TA
    - [ ] info.suedtirol.lp.website.CI
    - [ ] info.suedtirol.lp.website.TA
    - [ ] it.bz.mobility.analytics.webapp.CI
    - [ ] it.bz.mobility.analytics.webapp.TA
    - [x] it.bz.noi.today.CI
    - [x] it.bz.noi.today.TA
    - [ ] it.bz.opendatahub.website.CI
    - [ ] it.bz.opendatahub.website.TA
    - [x] it.bz.opendatahub.website.PD

* Developer Website v0.1 beta
* Tourism Data APIs v0.1 beta
* Mobility Data APIs v0.1 beta
* GTFS
* 4-star linked data
* AlpineBits API
* GDPR Compliance Guideline v1.0
* License & SLA Policy v1.0
* Data Privacy Management Policy v0.1 beta
* Cyber Security & Impact Assessment Policy v0.1 beta
* Software Architecture Guideline v0.1 beta
