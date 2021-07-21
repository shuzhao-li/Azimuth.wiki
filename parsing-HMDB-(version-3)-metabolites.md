
    parsing HMDB metabolites, using Python 2


    In [2]: tree = ET.parse('HMDB61114.xml')

    In [3]: root = tree.getroot()

    In [4]: for child in root: print child
    <Element 'version' at 0x10387fcd0>
    <Element 'creation_date' at 0x10387fd10>
    <Element 'update_date' at 0x10387fd90>
    <Element 'accession' at 0x10387fe10>
    <Element 'secondary_accessions' at 0x10387fe90>
    <Element 'name' at 0x10387fed0>
    <Element 'description' at 0x10387ff10>
    <Element 'synonyms' at 0x10387ff50>
    <Element 'chemical_formula' at 0x10387ff90>
    <Element 'average_molecular_weight' at 0x103888050>
    <Element 'monisotopic_moleculate_weight' at 0x1038880d0>
    <Element 'iupac_name' at 0x103888110>
    <Element 'traditional_iupac' at 0x103888150>
    <Element 'cas_registry_number' at 0x103888190>
    <Element 'smiles' at 0x1038881d0>
    <Element 'inchi' at 0x103888210>
    <Element 'inchikey' at 0x103888250>
    <Element 'taxonomy' at 0x103888290>
    <Element 'ontology' at 0x103888590>
    <Element 'state' at 0x103888790>
    <Element 'experimental_properties' at 0x103888810>
    <Element 'predicted_properties' at 0x103888890>
    <Element 'spectra' at 0x103892ed0>
    <Element 'biofluid_locations' at 0x103892f10>
    <Element 'tissue_locations' at 0x103892f50>
    <Element 'pathways' at 0x103892f90>
    <Element 'normal_concentrations' at 0x10389e050>
    <Element 'abnormal_concentrations' at 0x10389e0d0>
    <Element 'diseases' at 0x10389e110>
    <Element 'drugbank_id' at 0x10389e150>
    <Element 'drugbank_metabolite_id' at 0x10389e1d0>
    <Element 'phenol_explorer_compound_id' at 0x10389e250>
    <Element 'phenol_explorer_metabolite_id' at 0x10389e2d0>
    <Element 'foodb_id' at 0x10389e310>
    <Element 'knapsack_id' at 0x10389e350>
    <Element 'chemspider_id' at 0x10389e390>
    <Element 'kegg_id' at 0x10389e3d0>
    <Element 'biocyc_id' at 0x10389e410>
    <Element 'bigg_id' at 0x10389e450>
    <Element 'wikipidia' at 0x10389e490>
    <Element 'nugowiki' at 0x10389e4d0>
    <Element 'metagene' at 0x10389e510>
    <Element 'metlin_id' at 0x10389e550>
    <Element 'pubchem_compound_id' at 0x10389e590>
    <Element 'het_id' at 0x10389e5d0>
    <Element 'chebi_id' at 0x10389e610>
    <Element 'synthesis_reference' at 0x10389e650>
    <Element 'general_references' at 0x10389e690>
    <Element 'protein_associations' at 0x10389e710>



***


    import os
    import xml.etree.ElementTree as ET

    unpacked_dir = 'hmdb_metabolites/'
    # the hmdb_metabolites.xml file is a combined text
    excluded__ = ['hmdb_metabolites.xml']

    files = os.listdir(unpacked_dir)
    files = [f for f in files if '.xml' in f and f not in excluded__]
    # 41515 files in HMDB 3.5

    wanted = ['accession', 'name', 'chemical_formula', 'monisotopic_moleculate_weight', 'iupac_name', 'traditional_iupac', 'cas_registry_number', 'smiles', 'inchi', 'inchikey', 'pathways', 'normal_concentrations', 'abnormal_concentrations', 'diseases', 'drugbank_id', 'drugbank_metabolite_id', 'phenol_explorer_compound_id', 'phenol_explorer_metabolite_id', 'foodb_id', 'knapsack_id', 'chemspider_id', 'kegg_id', 'biocyc_id', 'bigg_id', 'wikipidia', 'nugowiki', 'metagene', 'metlin_id', 'pubchem_compound_id', 'het_id', 'chebi_id', 'protein_associations']



    def extract(root, x):
        y = root.find(x).text
        if y:
            return y.strip()
        else:
            return ''

    def parse_a_file(f, wanted):
        '''return as a string of parsed results
        '''
        tree = ET.parse(f)
        root = tree.getroot()
        return '\t'.join([extract(root, x) for x in wanted]) + '\n'

    #
    #
    #
    counter = 0
    s = '\t'.join(wanted) + '\n'
    for f in files:
        try:
            s += parse_a_file(os.path.join(unpacked_dir, f), wanted)
        except:
            print "Error in %s" %f

        counter += 1
        if '00' == str(counter)[-2:]:
            print counter

    out = open('parsed_HMDBmetabolites3.5.txt', 'w')
    out.write( s.encode('utf8') )
    out.close()











