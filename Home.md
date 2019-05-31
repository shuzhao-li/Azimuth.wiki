# Azimuth - internal development

This is the experimental noSQL database to store both experimental mass spec data (metabolites and other chemicals) and metabolic models, thus key infrastructure to enable continuous upgrade of metabolic knowledge.

This will be GCP based. We will experiment the design using various kinds and data models.

Starting points of experimental database v1 (Azimuth-proto-v1, 2019/06; Project Leads - Steve Pittard, Shuzhao Li):

* Import existing metabolic models into Azimuth-proto-v1 (**Shaojun Yu, Amnah Siddiqa**).

  Start with RECON3D.

* Import existing metabolite databases into Azimuth-proto-v1 (**Zhenghao Chu**).

  Start with HMDB.

* Upload experimental data from U2C to Azimuth-proto-v1 (**Zhenghao Chu, Yating Wang**).

  Start with two experiments, including MS1 and MS^n.

  We'll try out models for a chemical feature. 

  Each feature can be defined by m/z, retention time, mas intensity, total ion count, FWHM and peak shape, and meta information from the experiment (instrument, experiment ID, etc).

* Experimenting UI for data presentation and visualization (**Shaojun Yu, Zhenghao Chu**).

  This will be javasript based.

  Use http://adap.cloud/ and HMDB as starting examples.
