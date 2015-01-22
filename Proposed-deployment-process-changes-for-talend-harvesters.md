# Harvester Deployment Pipeline #

The deployment pipeline for talend harvesters describes the steps that need to be taken to deploy a new harvester to production. These steps are detailed fully in Section 4.6 of the following documentation: https://docs.google.com/document/d/1-E05wDMvI_Yy2Zz9m3D8DCWUjjkhPDJFm_jr9TvbUgc/edit. 

# Proposed Changes to the Pipeline #

Currently, Project Officers (POs) have access to Jenkins in order to deploy harvesters (as described in section 4.6.1 in the documentation). However, the proposed change to provide access for POs to modify databags within the chef-private repository, which is currently performed by developers. This will mean that harvester deployments can be conducted autonomously of the development team. The following points are noteworthy:

* We want to avoid adding an additional git repository for this task in favour of providing access to the current chef-private repo, due to the increased risk of errors in coordinating between multiple repositories (see https://github.com/aodn/harvesters/issues/154)
* There is an opportunity to tidy up the databag structure with respect to DB connection details and metadata parameters, which are consistent between harvester context params.
* The pull request based source control system used in the harvesters repo should also apply here.

The development team will provide support and guidance for the use of jenkins and chef-private. 
 

