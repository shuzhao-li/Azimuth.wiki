# Azimuth - internal development

This is the experimental noSQL database to store both experimental mass spec data (metabolites and other chemicals) and metabolic models, thus key infrastructure to enable continuous upgrade of metabolic knowledge.

This will be GCP based. We will experiment the design using various kinds and data models.

## Three sub-Databases, with associated applications

* serve released metabolic models (app: azimuth-serve)

  The operational model is similar to MiSigDB, which serves GSEA and community. 

* store information towards curating new reactions and pathways (app: azimuth-curate)

  An upgrade path of metabolic models.

* store processed, structured mass spectrometry data (app: azimuth-extract)

  Culminating computable data, enabling new scientific discoveries.

  **Also keeping a copy of common mass differences, including isotope/adducts


***
**To import mummichog models**
To download the data together with mummichog v1 src (v2 changed to JSON strings; this one is native Python):
https://pypi.org/project/mummichog1/#files

`shuzhao@N8:~/play/mummichog1$ ls`

`base.py          config.py               __init__.py  ng_modularity.py  reporting.py`
`command_line.py  functional_analysis.py  main.py      pydata            websnippets.py`

`shuzhao@N8:~/play/mummichog1$ ls pydata`

`fly_model_biocyc.py      human_model_mfn.py  mouse_model_biocyc.py`
`human_model_humancyc.py  __init__.py         yeast_model_biocyc.py`

`shuzhao@N8:~/play/mummichog1$ cd pydata`

`shuzhao@N8:~/play/mummichog1/pydata$ python`

`Python 2.7.15rc1 (default, Nov 12 2018, 14:31:15) `
`[GCC 7.3.0] on linux2`
`Type "help", "copyright", "credits" or "license" for more information.`

`>>> from human_model_mfn import *`

`>>> dir()`
`['__builtins__', '__doc__', '__name__', '__package__', 'cpd2pathways', 'cpd_edges', 'dict_cpds_def', 'dict_cpds_mass', 'edge2enzyme', 'edge2rxn', 'metabolic_pathways', 'metabolic_rxns', 'pathdotdict', 'version']`

`>>> metabolic_pathways[0]`
`{'cpds': ['CE6026', 'C01561', 'CE5079', 'CE6027', 'C01673', 'C01164', 'C00027', 'C05443', 'CE2206', 'CE2207', 'CE2204', 'CE2205', 'CE2202', 'CE2203', 'CE2201', 'CE1337'], 'rxns': ['RE1306', 'RE1307', 'RE1309', 'RE1308', 'RE1303', 'RE3142', 'RE2975', 'RE3143', 'RE3144', 'RE1310', 'RE1311', 'R03610', 'R03311'], 'ecs': ['1.14.13.-', '1.14.13.13'], 'id': 'mfn1v10path215', 'name': 'Vitamin D3 (cholecalciferol) metabolism'}`

`>>> metabolic_rxns[0]`
`{'reactants': ['C02909'], 'pathway': '1- and 2-Methylnaphthalene degradation', 'source': 'kegg_dre', 'products': ['C14099'], 'ecs': ['1.1.1.1'], 'cpds': ['C02909', 'C14099'], 'id': 'R06927'}`


**To import microbial models from Jeff Xia lab**
Download SQLite format:
https://www.metaboanalyst.ca/faces/docs/Models.xhtml

We should have these models accessible from Azimuth.

[Shuzhao 2019-09-03, updated 2020/2]



***
**Planning**

* Import existing metabolic models into Azimuth-proto-v1 

  Start with MFN in mummichog, then RECON3D.

* Import existing metabolite databases into Azimuth-proto-v1 

  Start with HMDB.

* Upload experimental data from U2C to Azimuth-proto-v1 

  Start with two experiments, including MS1 and MS^n.

  We'll try out models for a chemical feature. 

  Each feature can be defined by m/z, retention time, mas intensity, total ion count, FWHM and peak shape, and meta information from the experiment (instrument, experiment ID, etc).

* Experimenting UI for data presentation and visualization 

  This will be javasript based.

  Use Massbank of North America, http://adap.cloud/ and HMDB as starting examples.

## Future modeling

The metabolic models can become more elaborate. The COBRA project has a set of model definitions, which can be considered at next stage:

https://github.com/opencobra/cobrapy/tree/devel/cobra


