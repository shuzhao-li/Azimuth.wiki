# Using GCP firestore Python client to upload data

using collection/document/subcollection/document structure

### if needed

	shuzhao@red5:~/tools$ sudo apt install python3-virtualenv

	shuzhao@red5:~/tools$ virtualenv env_gcp

	shuzhao@red5:~/tools$ source env_gcp/bin/activate

	(env_gcp) shuzhao@red5:~/tools$ pip install --upgrade google-cloud-firestore

	(env_gcp) shuzhao@red5:~/projects/Azimuth$ export GOOGLE_APPLICATION_CREDENTIALS="/***/***.json"

### Code


	(env_gcp) shuzhao@red5:~/projects/Azimuth$ python
	Python 3.8.10 (default, Jun  2 2021, 10:49:15) 
	[GCC 9.4.0] on linux
	Type "help", "copyright", "credits" or "license" for more information.
	>>> 
	>>> import pickle

	>>> with open('metabolicModel_RECON3D_20210510.pickle', 'rb') as f:
	...   mydata = pickle.load(f)
	... 
	>>> 


	>>> len(mydata)
	5
	>>> mydata.keys()
	dict_keys(['id', 'list_of_reactions', 'list_of_compounds', 'list_of_pathways', 'meta_data'])
	>>> mydata['meta_data']
	{'species': 'human', 'version': '', 'sources': ['https://github.com/VirtualMetabolicHuman, retrieved 2021-05-08'], 'status': '', 'last_update': '20210510', 'note': 'RECON3D cloned from https://github.com/VirtualMetabolicHuman, 2021-05-08.\nCompounds are decompartmentalized, but Reactions are not. \nThe redundant metabolites will be merged ad hoc when pathways and reactions are pulled.\n'}
	>>> 
	>>> len(mydata['list_of_reactions'])
	13543
	>>> len(mydata['list_of_compounds'])
	4140
	>>> 
	>>> len(mydata['list_of_pathways'])
	111
	>>> 
	>>> mydata['list_of_reactions'][0]
	{'id': '10FTHF5GLUtl', 'reactants': ['10fthf5glu'], 'products': ['10fthf5glu']}
	>>> 
	>>> mydata['list_of_compounds'][0]
	{'id': '10fthf5glu', 'name': '10-Formyltetrahydrofolate-[Glu](5)', 'identifiers': {'inchi': 'InChI=1/C40H51N11O19/c41-40-49-32-31(37(66)50-40)43-19(15-42-32)16-51(17-52)20-3-1-18(2-4-20)33(62)47-24(38(67)68)5-10-26(53)44-21(6-11-27(54)55)34(63)45-22(7-12-28(56)57)35(64)46-23(8-13-29(58)59)36(65)48-25(39(69)70)9-14-30(60)61/h1-4,17,19,21-25,43H,5-16H2,(H,44,53)(H,45,63)(H,46,64)(H,47,62)(H,48,65)(H,54,55)(H,56,57)(H,58,59)(H,60,61)(H,67,68)(H,69,70)(H4,41,42,49,50,66)/p-6'}, 'neutral_formula': '', 'charge': -6, 'charged_formula': 'C40H45N11O19', 'neutral_mono_mass': 0.0, 'SMILES': '', 'inchi': ''}
	>>> 
	>>> mydata['id']
	'az_RECON3D_20210510'
	>>> 
	>>> 
	>>> from google.cloud import firestore
	>>> 
	>>> db = firestore.Client()
	>>> 
	>>> ref = db.collection('Testing')
	>>> # to read existing documents 
	>>> docs = ref.stream()
	>>> 
	>>> for doc in docs:
	...   print(doc.to_dict())
	... 
	{'a': 'b', 'c': 'd'}
	{'a': 'b', 'c': 'd'}
	>>> 
	>>> # this is in Azimuth, not stage
	>>> # to test subcollections
	>>> 
	>>> # create document for this metabolic model
	>>> 
	>>> m_ref = db.collection('Testing').document( mydata['id'] )
	>>> 

	>>> mydata['list_of_pathways'][0]
	{'id': 'group1', 'name': 'Alanine and aspartate metabolism', 'list_of_reactions': ['AGTim', 'AGTix', 'ARGSS', 'ASNNm', 'ASNS1', 'ASPNATm', 'ASPTAm', 'DASPO1p', 'NACASPAH', 'RE1473C', 'RE2031M', 'RE2642C', 'ALAR', 'ASPTA', 'r0127', 'ARGSL']}
	>>> # This will upload all pathways via pathway objects:
	>>> for pathway in mydata['list_of_pathways']:
	...   path_ref = m_ref.collection(u'list_of_pathways').document( pathway['id'] )
	...   path_ref.set( pathway )
	... 

	>>> m_ref.set({'meta_data': mydata['meta_data']})
	update_time {
	  seconds: 1626987477
	  nanos: 1217000
	}

### I didn't do reactions or compounds there - they will take some time

	## This will take a while!!

	>>> mydata['list_of_reactions'][0]
	{'id': '10FTHF5GLUtl', 'reactants': ['10fthf5glu'], 'products': ['10fthf5glu']}
	>>> 
	>>> # do reactions
	>>> for rxn in mydata['list_of_reactions']:
	...   rxn_ref = m_ref.collection(u'list_of_reactions').document( rxn['id'] )
	...   rxn_ref.set( rxn )









