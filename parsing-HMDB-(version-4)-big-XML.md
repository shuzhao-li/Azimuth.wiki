Will merge into mass2chem.

HMDB 4 uses one large XML file for all metabolites. 

Need lxml for performance.

Need throttle for file > 2 GB. Larger files will have to be partitioned, depending on memeory limit.


    from lxml import etree as ET 

    infile = 'serum_metabolites.xml'

    # fields to retrieve
    wanted = ['accession', 'name', 'chemical_formula', 'monisotopic_molecular_weight', 'iupac_name', 
        'traditional_iupac', 'cas_registry_number', 'smiles', 'inchi', 'inchikey', 'pathways', 
        'normal_concentrations', 'abnormal_concentrations', 'diseases', 'drugbank_id', 
        'drugbank_metabolite_id', 'phenol_explorer_compound_id', 'phenol_explorer_metabolite_id', 
        'foodb_id', 'knapsack_id', 'chemspider_id', 'kegg_id', 'biocyc_id', 'bigg_id', 'wikipidia', 
        'nugowiki', 'metagene', 'metlin_id', 'pubchem_compound_id', 'het_id', 'chebi_id', 'protein_associations']

    def extract(obj_metabolite, x):
        try:
            y = obj_metabolite.find(x).text.strip()
            if y:
                return y
            else: return ''
        except AttributeError: 
            return ''

    def extract_dict(obj_metabolite, wanted, prefix):
        result = {}
        for x in wanted:
            result[x] = extract(obj_metabolite, prefix+x)
        return result

    def parse_a_file(f, wanted, prefix='{http://www.hmdb.ca}'):
        '''
        Input
        =====
        f: HMDB 4 XML file
        wanted: fields to retrieve
        prefix: prefix that is used in the XML file

        Return
        ======
        return as a list of dictionaries. 
        '''
        tree = ET.parse(f)
        root = tree.getroot()
        print("Found %d entries." %len(root))

        results = []
        for child in root:
            results.append(extract_dict(child, wanted, prefix=prefix))

        return results

The above does not deal with nested structures either. E.g.

	  <normal_concentrations>
	    <concentration>
	      <biospecimen>Blood</biospecimen>
	      <concentration_value/>
	      <concentration_units/>
	      <subject_age>Adult (&gt;18 years old)</subject_age>
	      <subject_sex>Male</subject_sex>
	      <subject_condition>Normal</subject_condition>
	      <comment>Detected by GC-MS</comment>
	      <references>
		<reference>
		  <reference_text>Bicikova M, Hill M, Ripova D, Mohr P, Hampl R: Determination of steroid metabolome as a possible tool for laboratory diagnosis of schizophrenia. J Steroid Biochem Mol Biol. 2013 Jan;133:77-83. doi: 10.1016/j.jsbmb.2012.08.009. Epub 2012 Aug 24.</reference_text>
		  <pubmed_id>22944140</pubmed_id>
		</reference>
	      </references>
	    </concentration>
	    <concentration>
	      <biospecimen>Blood</biospecimen>
	      <concentration_value>0.00065 (0.00053-0.00088)</concentration_value>
	      <concentration_units>uM</concentration_units>
	      <subject_age>Adult (&gt;18 years old)</subject_age>
	      <subject_sex>Both</subject_sex>
	      <subject_condition>Normal</subject_condition>
	      <references>
		<reference>
		  <reference_text>Kancheva L, Hill M, Vcelakova H, Vrbikova J, Pelikanova T, Starka L: The identification and simultaneous quantification of neuroactive androstane steroids and their polar conjugates in the serum of adult men, using gas chromatography-mass spectrometry. Steroids. 2007 Oct;72(11-12):792-801. Epub 2007 Jul 10.</reference_text>
		  <pubmed_id>17716701</pubmed_id>
		</reference>
	      </references>
	    </concentration>

Need to fine tune for those applications.
