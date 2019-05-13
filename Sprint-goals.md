## Until Autumn

* Documentation - consolidate [Documentation](https://github.com/NBISweden/swefreq/wiki/Documentation)
  - System and processes in swefreq-config, in `docs` subdirectory (JohanV)
* Bugfixing

* Tuesday standups every other even week at 14.00.



## Sprint 38

* Documentation - consolidate [Documentation](https://github.com/NBISweden/swefreq/wiki/Documentation)
  - System and processes in swefreq-config, in `docs` subdirectory (JohanV)
* Swefreq site
  - sFTP should use postgres database.
  - Bugfix, show variants when ALT=*
  - Merge develop into master
  - Make test deploy and rollback on dev
  - Deploy to production
* Beacon
  - Deploy beacon to production
  - Update fi beacon-network and the other beacon network (double check whether new datasets show up)
  - Tests for BND, find some test-case.
  - How and when is access levels for more detailed information defined in the specification
* Create user stories for derived and/or related datasets
  - HLA predictions
  - Structural variants
  - CYP
  - Or just plain same study on the same dataset


Sprint review **13 May, 2019, 13:00 - E10:3314**
_https://sunet.zoom.us/j/435963356_


## Sprint 37

* Documentation - consolidate [Documentation](https://github.com/NBISweden/swefreq/wiki/Documentation)
  - System and processes in swefreq-config, in `docs` subdirectory (JohanV)
* Keep all nucleotides in variants
```
22      20118621        .       TG      T,TGGG,TGGGG,TGG        172808 
```
* Beacon
  - Controlled access - sondera terrängen.
  - Tests for BND, find some test-case.
* Use new beacon on swefreq
* SFTP should use postgres database.
* Change heading on `population frequencies` to `dataset frequencies` (including column header).
* Ability to specify that a dataset don't need approval for downloads (still registered).


Sprint review **29 April, 2019, 14:00 - E10:3314**
_https://sunet.zoom.us/j/435963356_


## Sprint 36

* Documentation - consolidate [Documentation](https://github.com/NBISweden/swefreq/wiki/Documentation)
  - Documentation about code in the repo and generated to read the docs!
  - System and processes in swefreq-config, in `docs` subdirectory (JohanV)
* Database migration (Linus)
  - Merge `feature/browser-postgres` into `develop`.
* Beacon
  - Handover mechanism
     - Code in beacon
     - URL handlers in browser
  - Controlled access - sondera terrängen.
  - Tests for BND, find some test-case.
* Use new beacon on swefreq
* SFTP should use postgres database.
* Monitor request time in monitor with ⏰ 


Sprint review **15 April, 2019, 14:00 - E10:3314**
_https://sunet.zoom.us/j/435963356_


## Sprint 35

* Documentation - consolidate
  - Documentation about code in the repo and generated to read the docs!
  - System and processes in swefreq-config, in `docs` subdirectory (JohanV)
* Deploy before postgres migration
  - `master` merge
  - Deploy to production
* Database migration (Linus)
  - Postgres migration (`feature/postgres-database`)
    - Reference genome in dataset_version table
    - Merge to `develop`
  - Browser migration to postgres
    - Create test datset
* Beacon 1.0
  - Put Elixir Beacon nginx config in Ansible (JohanV)
  - Document what we support, what we don't support and what we are confused about. In `docs/` subfolder.
     - Should include information about event types, what we have and how we support or not support them.


Sprint review **25 March, 2019, 13:00 - E10:3314**
_https://sunet.zoom.us/j/435963356_


## Sprint 34

* Documentation - consolidate
  - Documentation about code in the repo and generated to read the docs!
  - System and processes in swefreq-config, in `docs` subdirectory (JohanV)
* RSID
* Deploy before postgres migration
  - `master` merge
  - Deploy to production
* Database migration (Linus)
  - Postgres migration (`feature/postgres-database`)
    - Reference genome in dataset_version table
    - Merge to `develop`
  - Browser migration to postgres
    - Test with complete datasets
* Beacon 1.0
  - Column(s) signalling inclusion of dataset in beacon and/or browser
  - Put Elixir Beacon nginx config in Ansible (JohanV)
  - 0/1 coordinate transformation
  - More types of events, INV, DUP, MSNP(?)
    - Do we have these in our datasets?
    - Expand datamodel to include event type?


Sprint review **11 March, 2019, 11:00 - E10:3314**
_https://sunet.zoom.us/j/435963356_


## Sprint 33

* Documentation - consolidate
  - Documentation about code in the repo and generated to read the docs and/or sphinx?
  - System and processes in swefreq-config, in `docs` subdirectory (JohanV)
* Database migration (Linus)
  - Mongo migration
  - Parser for loading vcf-data
* Beacon 1.0
  - Generate a dataset with nonsensitive data
    + Should support all currently supported types of queries (1.0)
  - Put Elixir Beacon nginx config in Ansible (JohanV)


Sprint review **25 February, 2019, 13:00 - E10:3314**
_https://sunet.zoom.us/j/435963356_

## Sprint 32

* Documentation - consolidate
  - Put information on the meta-documentation page.
* LoF Annotation of ACpop - #486
* Database migration
  - Mongo migration
  - Test PostgreSQL user credential against frontend on swefreq-dev
* Elastic 
  - In Ansible (container name swefreq-monitoring)
  - UI on https://swefreq.nbis.se/_monitoring
* Beacon 1.0
  - Generate a dataset with nonsensitive data
    + Talk with the beacon project
    + Should support all currently supported types of queries (1.0)
  - Put Elixir Beacon nginx config in Ansible

Sprint review **4 February, 2019, 13:00 - E10:3314**  
_https://sunet.zoom.us/j/435963356_


## Sprint 31

* Have new ACpop dataset privately visible in production web. [#492](https://github.com/NBISweden/swefreq/issues/493)
* Method for completely new user to get sFTP credentials - [#480](https://github.com/NBISweden/swefreq/issues/480)
* Beacon 1.0
  - Tests with randomised data
  - Support more of the data model
  - Join the Finnish network
* Test PostgreSQL user credential against frontend on swefreq-dev

Sprint review **14 January, 2019, 13:00 - E10:3314**  
_https://sunet.zoom.us/j/435963356_


## Sprint 30
* Have new ACpop dataset visible in dev web. [#492](https://github.com/NBISweden/swefreq/issues/492)
* Method for completely new user to get sFTP credentials - [#480](https://github.com/NBISweden/swefreq/issues/480)
* Correct source IPs in tornado logs - [#481](https://github.com/NBISweden/swefreq/issues/481)
  * Into production.
* Beacon 1.0
  * PostgreSQL database ready for beacon - [#482](https://github.com/NBISweden/swefreq/issues/482)
  * Swegen data in postgres database
  * Beacon running on hz
  * Exposed to the internet
* Test PostgreSQL user credential against frontend

Sprint review **17 december, 13:00 - E10:3314**  
_https://sunet.zoom.us/j/435963356_

## Sprint 29
* Add new ACpop dataset - [#475](https://github.com/NBISweden/swefreq/issues/475)
  * Speed thinning
* Method for completely new user to get sFTP credentials - [#480](https://github.com/NBISweden/swefreq/issues/480)
* Correct source IPs in tornado logs - [#481](https://github.com/NBISweden/swefreq/issues/481)
  * Into production.
* PostgreSQL database ready for beacon - [#482](https://github.com/NBISweden/swefreq/issues/482)
  * Finnish compatibility
  * Test beacon in dev container
* Test PostgreSQL user credential against frontend

Sprint review **3 December 13:00 - E10:3314**  
_https://sunet.zoom.us/j/435963356_


## Sprint 28
* Add new ACpop dataset - [#475](https://github.com/NBISweden/swefreq/issues/475)
* Method for completely new user to get sFTP credentials - [#480](https://github.com/NBISweden/swefreq/issues/480)
* Correct source IPs in tornado logs - [#481](https://github.com/NBISweden/swefreq/issues/481)
* PostgreSQL database ready for beacon - [#482](https://github.com/NBISweden/swefreq/issues/482)

Sprint review **19 November, 13:00 - E10:3314**  
_https://sunet.zoom.us/j/435963356_


## Sprint 27
* Finalize adding of ACpop dataset - [#431](https://github.com/NBISweden/swefreq/issues/431)
* Browser integration tab in Prod - [#362](https://github.com/NBISweden/swefreq/issues/362)

Sprint review **13 August, 13:00 - E10:3309**  
_https://sunet.zoom.us/j/435963356_

## Sprint 26
* Adding of ACpop dataset - [#431](https://github.com/NBISweden/swefreq/issues/431)
  * SweFreq
  * GenomeBrowser
*  Browser integration tab - [#362](https://github.com/NBISweden/swefreq/issues/362)

Sprint review **21 June, 14:30 - E10:3309**  
_https://sunet.zoom.us/j/435963356_

## Sprint 25
* Demonstrate adding of second dataset - [#431](https://github.com/NBISweden/swefreq/issues/431)
  * SweFreq
  * GenomeBrowser
  * Checklist for adding a dataset
*  Browser integration tab - [#362](https://github.com/NBISweden/swefreq/issues/362)

Sprint review **1 June, 11:00 - E10:3309**  
_https://sunet.zoom.us/j/435963356_

## Sprint 24
* Demonstrate adding of second dataset - [#431](https://github.com/NBISweden/swefreq/issues/431)
  * SweFreq
  * GenomeBrowser
  * Checklist for adding a dataset
*  Browser integration tab - [#362](https://github.com/NBISweden/swefreq/issues/362)

Sprint review **18 May, 10:00 - E10:3309**  
_https://sunet.zoom.us/j/435963356_

## Sprint 23
* Demonstrate adding of second dataset - [#431](https://github.com/NBISweden/swefreq/issues/431)
  * SweFreq
  * GenomeBrowser
  * Documentation?
*  Update links in browser headers (auto-rendered) - [#362](https://github.com/NBISweden/swefreq/issues/362)


Sprint review **4 May, 14:30 - E10:3309**  
_Join from PC, Mac, Linux, iOS or Android: https://sunet.zoom.us/j/435963356_

## Sprint 22
* Release everything
  * [#369](https://github.com/NBISweden/swefreq/issues/369) Set up sftp inbox
  * [#434](https://github.com/NBISweden/swefreq/issues/434) New SweGen dataset release with corrected allele freq's on X & Y (_US01:02 - Add dataset_)
  * [#435](https://github.com/NBISweden/swefreq/issues/435) & [#436](https://github.com/NBISweden/swefreq/issues/436) Bioschemas markup for datasets and site (_US14 - Bioschema markup of datasets_)
  * [#444](https://github.com/NBISweden/swefreq/issues/444) User account UI (upload credentials etc)
  * [#437](https://github.com/NBISweden/swefreq/issues/437)  Separate database field (and GUI rendering) for specified instructions and contact details (_US02:05 Request access to individual data_)
  * [#449](https://github.com/NBISweden/swefreq/issues/449) Update the Elixir OIDC endpoint

Sprint review **13 April, 14:30 - E10:3309**  
_Join from PC, Mac, Linux, iOS or Android: https://sunet.zoom.us/j/435963356_

## Sprint 21
* Adding a new dataset (_US01:02 - Add dataset_)
  * [#369](https://github.com/NBISweden/swefreq/issues/369) Set up sftp inbox
  * [#431](https://github.com/NBISweden/swefreq/issues/431) Add test dataset
  * [#432](https://github.com/NBISweden/swefreq/issues/432) Scripts or checklists (procedures) for loading vcf data to genome browser instance
* [#433](https://github.com/NBISweden/swefreq/issues/433) New browser release not showing allele freq's (_US06 - Browse datasets_)
  * [#434](https://github.com/NBISweden/swefreq/issues/434) New SweGen dataset release w/o "allele freq" (_US01:02 - Add dataset_)
* [#435](https://github.com/NBISweden/swefreq/issues/435) & [#436](https://github.com/NBISweden/swefreq/issues/436) Bioschemas markup for datasets and site (_US14 - Bioschema markup of datasets_)
* [#444](https://github.com/NBISweden/swefreq/issues/444) User account UI (upload credentials etc)

Sprint review **29 March, 9:00 - E10:2309**  
_Join from PC, Mac, Linux, iOS or Android: https://sunet.zoom.us/j/435963356_

## Sprint 20
* Adding a new dataset (_US01:02 - Add dataset_)
  * [#369](https://github.com/NBISweden/swefreq/issues/369) Set up sftp inbox
  * [#431](https://github.com/NBISweden/swefreq/issues/431) Add test dataset
  * [#432](https://github.com/NBISweden/swefreq/issues/432) Scripts or checklists (procedures) for loading vcf data to genome browser instance
* [#433](https://github.com/NBISweden/swefreq/issues/433) New browser release not showing allele freq's (_US06 - Browse datasets_)
  * [#434](https://github.com/NBISweden/swefreq/issues/434) New SweGen dataset release w/o "allele freq" (_US01:02 - Add dataset_)
* [#435](https://github.com/NBISweden/swefreq/issues/435) & [#436](https://github.com/NBISweden/swefreq/issues/436) Bioschemas markup for datasets and site (_US14 - Bioschema markup of datasets_)
* [#444](https://github.com/NBISweden/swefreq/issues/444) User account UI (upload credentials etc)

Sprint review **15 March, 14:30 - E10:3309**  
_Join from PC, Mac, Linux, iOS or Android: https://sunet.zoom.us/j/435963356_

## Sprint 19
* Adding a new dataset (_US01:02 - Add dataset_)
  * [#369](https://github.com/NBISweden/swefreq/issues/369) Set up sftp inbox
  * [#431](https://github.com/NBISweden/swefreq/issues/431) Add test dataset
  * [#432](https://github.com/NBISweden/swefreq/issues/432) Scripts or checklists (procedures) for loading vcf data to genome browser instance
* [#433](https://github.com/NBISweden/swefreq/issues/433) New browser release not showing allele freq's (_US06 - Browse datasets_)
  * [#434](https://github.com/NBISweden/swefreq/issues/434) New SweGen dataset release w/o "allele freq" (_US01:02 - Add dataset_)
* [#435](https://github.com/NBISweden/swefreq/issues/435) & [#436](https://github.com/NBISweden/swefreq/issues/436) Bioschemas markup for datasets and site (_US14 - Bioschema markup of datasets_)
* [#437](https://github.com/NBISweden/swefreq/issues/437)  Separate database field (and GUI rendering) for specified instructions and contact details (_US02:05 Request access to individual data_)

Sprint review **26 February, 10:00 - E10:2309**  
_Join from PC, Mac, Linux, iOS or Android: https://sunet.zoom.us/j/435963356_

## Sprint 18
* Adding a new dataset (_US01:02 - Add dataset_)
  * [#369](https://github.com/NBISweden/swefreq/issues/369) Set up sftp inbox
  * UI for inbox credentials
  * Add new dataset(s) - _dependent on receiving files_
* User interface for converting Google login users to ELIXIR ID.
* Exclude estimated allele frequencies from SweGen dataset => new dataset release
* New browser release not showing allele freq's
* _Re-prioritise user stories_

Sprint review **9 February, 10:00 - E10:3314**  
_Join from PC, Mac, Linux, iOS or Android: https://sunet.zoom.us/j/435963356_

## Sprint 17
* Adding a new dataset (_US01:02 - Add dataset_)
  * [#369](https://github.com/NBISweden/swefreq/issues/369) Set up sftp inbox
  * Add new dataset(s) - _dependent on receiving files_
  * [#393](https://github.com/NBISweden/swefreq/issues/393) Implement using only one copy of reference datasets in Browser
* User interface for converting Google login users to ELIXIR ID.
* Investigate support for GRChg38 datasets - Browser etc
* Exclude estimated allele frequencies from SweGen dataset => new release

Sprint review **25 January, 13:00 - E10:**  
_Join from PC, Mac, Linux, iOS or Android: https://sunet.zoom.us/j/435963356_

## Sprint 16
* Adding a new dataset (_US01:02 - Add dataset_)
  * [#369](https://github.com/NBISweden/swefreq/issues/369) Set up sftp inbox
  * Add new dataset(s) - _dependent on receiving files_
  * [#393](https://github.com/NBISweden/swefreq/issues/393) Implement using only one copy of reference datasets in Browse
* [#306](https://github.com/NBISweden/swefreq/issues/306) Use ELIXIR AAI instead of Google (_US01:03 - Clear interface, US04 - Data access control_)
* [#394](https://github.com/NBISweden/swefreq/issues/394)Test checklist for Browser (_US01:03 - Clear interface, US04 - Data access control_)

Sprint review **15 January, 15:00 - E10:3314**  
_Join from PC, Mac, Linux, iOS or Android: https://sunet.zoom.us/j/435963356_

## Sprint 15
* Adding a new dataset (_US01:02 - Add dataset_)
  * [#241](https://github.com/NBISweden/swefreq/issues/241) Scripts for metadata in SweFreq  (_US02 - Describe a dataset_) 
    * Document process
  * [#369](https://github.com/NBISweden/swefreq/issues/369) Set up sftp inbox
  * Add new dataset(s) - _dependent on sftp inbox_
  * [#384](https://github.com/NBISweden/swefreq/issues/384) Investigate possibility to avoid loading reference datasets more than once in Browser
* [#306](https://github.com/NBISweden/swefreq/issues/306) Use ELIXIR AAI instead of Google (_US01:03 - Clear interface, US04 - Data access control_)

Sprint review **6 December, 15:30 - E10:2314**  
_Join from PC, Mac, Linux, iOS or Android: https://sunet.zoom.us/j/103790390_

## Sprint 14
* [#30](https://github.com/NBISweden/swefreq/issues/30) Temporary links to datasets (_US01 - Share a dataset, US05 - Download whole dataset_)
* [#345](https://github.com/NBISweden/swefreq/issues/345) Refactor angular and backend architecture (_US01 - Share a dataset, US05 - Download whole dataset_)
* Adding a new dataset (_US01:02 - Add dataset_)
  * [#241](https://github.com/NBISweden/swefreq/issues/241) Scripts for metadata in SweFreq  (_US02 - Describe a dataset_) 
  * Document process
* [#306](https://github.com/NBISweden/swefreq/issues/306) ELIXIR AAI support design - _dependent on response from ELIXIR_ (_US01:03 - Clear interface, US04 - Data access control_)
* [#352](https://github.com/NBISweden/swefreq/issues/352) Investigate possibility to get Swedish ExAC data into SweFreq (_US01 - Share a dataset_)

Sprint review **22 November, 14:00 - E10:2309**  
_Web browser_: https://vconf.kth.se/. Set **SciLifeLab2** as conference room. Pincode: **8800**;  
_SIP/H323_: connect to **SciLifeLab2@vconf.kth.se** 

## Sprint 13
* Temporary links to datasets (_US01 - Share a dataset, US05 - Download whole dataset_)
* Refactor angular and backend architecture (_US01 - Share a dataset, US05 - Download whole dataset_)
* Adding a new dataset (_US01:02 - Add dataset_)
  * Load to genome browser (_US06 - Browse datasets_)
  * Scripts for metadata (_US02 - Describe a dataset_) 
  * Document process
* ELIXIR AAI support design - _dependent on response from ELIXIR_ (_US01:03 - Clear interface, US04 - Data access control_)
* Investigate possibility to get Swedish ExAC data into SweFreq (_US01 - Share a dataset_)

Sprint review **6 November, 15:00 - E10:3314**  
_Web browser_: https://vconf.kth.se/. Set **SciLifeLab** as conference room. Pincode: **8800**;  
_SIP/H323_: connect to **SciLifeLab@vconf.kth.se** 


## Sprint 12
* Refactor angular and backend architecture (_US01 - Share a dataset, US05 - Download whole dataset_)
* Schema changes for logging (_US08 - Dataset statistics_)
* Test adding a new dataset (_US01:02 - Add dataset_)
  * Load to genome browser (_US06 - Browse datasets_)
  * Scripts for metadata (_US02 - Describe a dataset_) 
  * Document process
* ELIXIR AAI support design - _dependent on response from ELIXIR_ (_US01:03 - Clear interface, US04 - Data access control_)

Sprint review **23 October, 15:00 - E10:2314**  
_Web browser_: https://vconf.kth.se/. Set **SciLifeLab** as conference room. Pincode: **8800**;  
_SIP/H323_: connect to **SciLifeLab@vconf.kth.se** 

## Sprint 11
* ELIXIR AAI support - design process, also handling old Google ID logins (_US01:03 - Clear interface, US04 - Data access control_)
* Dataset version interface (_US05 - Download whole datasets_)
* Test adding a new dataset (_US01:02 - Add dataset_)
  * Load to genome browser (_US06 - Browse datasets_)
  * Scripts for metadata (_US02 - Describe a dataset_) 
  * Document process

Sprint review **10 October, 14:00 - E10:3102**

## Sprint 10
* Beacon for each dataset
* Remodel dataset metadata (Sample set cardinality, Sample Collection, ...)
* New layout to Production server

Sprint review **26 September, 14:30 - E10:3102**

## Sprint 9
* Make a dataset page template
* Finalize rebuild of the swefreq start page
* Extend db schema for private datasets
* Extend db schema for temporary file links

Sprint review **11 September, 15:00 - E10:3314**

## Sprint 8
* Make a dataset page template
  * Include a second "fake" dataset
* Rebuild the swefreq start page
* Investigate vcf-miner (& Gnomad)

Sprint review **28 August, 10:00 - E10:2314**

## Sprint 7
* Reproduce current site dataset info with data held in new schema
* User survey
* Study and dataset metadata specifications
* Investigate vcf-miner

Sprint review **28 June, 10:00 - E10:3314**

## Sprint 6
* Merge local Exac changes to gnomad code base
* Fix download response delay
* Reproduce current site dataset info with data held in new schema
* User survey
* Study and dataset metadata specifications

Sprint review **7 June, 14:00 - E10:3314**

## Sprint 5
* Reproduce current site user management with data held in new schema (**done**)
* Merge local Exac changes to gnomad code base
* Move data to right location for off-site backup (**done**)
* Study and dataset metadata specifications
* User survey

Sprint review **16 May, 14:00 - E10:3314**


## Sprint 4

* New database schema to support new site
* _Start_ migrating to new schema -> reproduce current site with data held in new schema (instead of hardcoded pages)
* Investigate gnomad browser as replacement for Exac
* Sort out backup of Hertz and mysql database

Sprint review **28 April, 11:00**
* Introduce Study and relevant metadata to the db schema
  * **Johan R** to provide relevant field
* First step: user login
* gnomad should work
* backup
  * user db backed up every hour
  * off-site backup at UU IT - TSM