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
