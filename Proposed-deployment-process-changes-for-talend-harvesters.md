# Harvester Deployment Pipeline #

The deployment pipeline for talend harvesters describes the steps that need to be taken to deploy a new harvester to production. These steps are detailed fully in Section 4.6 of the following documentation: https://docs.google.com/document/d/1-E05wDMvI_Yy2Zz9m3D8DCWUjjkhPDJFm_jr9TvbUgc/edit. 

# Proposed Changes to the Pipeline #

Currently, two Project Officers (Loz and Xavier) have access to Jenkins in order to deploy harvesters (as described in section 4.6.1 in the documentation). However, the proposed change to provide access for POs to modify databags within the chef-private repository, which is currently performed by developers. This will mean that harvester deployments can be conducted autonomously of the development team. The following chef files need to be accessible in order to deploy a new harvester from scratch. Not all of these files need to be accessed to update an existing harvester:

* data_bags/imos_artifacts/harvester_name.json (most commonly updated).
* data_bags/node/14-nsp-mel.emii.org.au.json and data_bags/node/9-nsp-mel.emii.org.au.json.
* data_bags/talend/harvester_name.json
* data_bags/postgresql_roles/dbprod_main_rc.json and data_bags/postgresql_roles/dbprod_main.json
* data_bags/postgresql_databases/harvest_rc.json and data_bags/postgresql_databases/harvest.json

There are two pathways to solve this problem identified so far:

1.  We provide complete access to the current chef-private repo to two members of the PO team. 

    * Advantage: reducing risk of errors in coordinating between multiple repositories (see https://github.com/aodn/harvesters/issues/154). 
    * Disadvantage: opening all NSP access passwords to two new users is a major problem. For example, if the users leave for whatever reason, ALL passwords must be changed. Since jenkins (other?) private keys are stored in chef, this also gives PO sudo root access to all NSP, Nectar, AWS instances. 

2. We create another chef-private PO specific repo with access to only the files defined above.
    
    * Advantage: reduces password access problem as described above.
    * Advantage: can easily rework the existing databag structure to reduce repetition and improve consistency (for example, there are a large amount of repeated terms within databags that could be consolidated and a consistent naming scheme can be introduced).
    * Disadvantage: corollary of advantage in part 1. Increased risk of errors in maintaining 3 concurrent repos.

3. Split config in to chef config and talend config
i.e. analyse what configuration "belongs" in chef, and what "belongs" with the harvester code, and migrate config following this.  Config that harvester authors need to change goes in harvester repo (which they obviously already have access to).  Favour convention over configuration where possible to cut down on the number of configuration elements (e.g. for database, schema names)

    * Advantage: no need to open up chef-private
    * Advantage: no added complication from additional git repos
    * Advantage: logical separation of configuration "categories"
    * Disadvantage: more work than (1) and (2)
    * Disadvantage: may not even be possible?
 
4. No access to password and schemas, but blow away Talend databags in chef-private altogether and run context parameters directly from within the Talend harvester.

    * Advantage: no duplication.
    * Advantage: no need to open up chef-private.
    * Disadvantage: context params would need to be injected for RC and Production environments. May not even be possible and will certainly be the most additional work for dev team.

