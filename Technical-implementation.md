
Metabolic models consist of reactions and pathways.
* from existing databases if license compatible
* new curation, also open to public submission.
* computational inference (including from network reconstruction)

We can start by importing JSON models from mummichog 2 into Azimuth.

The metabolic models will serve Mummichog, as from remote database.

Metabolites include known and unknown.

An empirical compound can carry probabilistic annotations. Driven by experimental data.


The database will be open to public submission in the future.


## Using Google Firestore client to access Azimuth

Doc on Google Firestore client:
https://cloud.google.com/firestore/docs/quickstart-servers


Used for Azimuth:
**set credentials**
`$ export GOOGLE_APPLICATION_CREDENTIALS="/***/***.json"`

**Need install google.cloud and likely more clients**

`>>> from google.cloud import firestore`

`>>> db = firestore.Client()`

`>>> for R in metabolic_rxns:`

`>>>   dref = db.collection(u'reactions').document( R['id'] )`

`>>>   R['species'] = 'hsa'`

`>>>   dref.set(R)`









