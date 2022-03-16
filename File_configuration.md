The configuration file is used to control how information is extracted from a file and how this information is put into the tsv files. For each file a row in the CSV file is required with the following columns:

**generation_type** (required)  
Controls how the generator extracts information from the file. Currently only "glygen_data" is supported which refers to CSV files in the [GlyGen data portal](https://data.glygen.org).

**file_url** (required)  
URL to the actual CSV file.

**bco_url** (optional)  
URL to the BCO JSON file.

**local_id** (required)  
Local ID to be used for the CFDE metadata.

**persistent_id** (required)  
Persistent ID to be used for the CFDE metadata.

**creation_time** (required)  
Time the file was created.

**file_format** (optional)  
An [EDAM CV term ID](https://www.ebi.ac.uk/ols/ontologies/edam/terms?iri=http%3A%2F%2Fedamontology.org%2Fformat_1915&viewMode=All&siblings=false) identifying the digital format of this file. (e.g., format:3752 ).

**data_type** (optional)  
An [EDAM CV term ID](https://www.ebi.ac.uk/ols/ontologies/edam/terms?iri=http%3A%2F%2Fedamontology.org%2Fdata_0006&viewMode=All&siblings=false) identifying the type of information stored in this file (e.g. RNA sequence reads). 

**mime_type** (required)  
[MIME type ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types) of this file.

**protein** (optional)  
Identifies how to find the UniProtKB protein ID. Allowed value is the label of the column header for the protein column (e.g., uniprotkb_canonical_ac).

**gene** (optional)  
Identifies how to find the Ensembl gene ID. Possible values are
* Name of the column that contains the gene information (e.g., gene) in Ensembl ID
* Name of the column that contains the gene information and the mapping file that contains the mapping to Ensembl ID (e.g., file:gene:gene2Ensembl.csv). The file is a two column CSV file with the first column being column values from the data CSV and the second Ensembl IDs. 

**glycan** (optional)  
Identifies how to find the Ensembl gene ID. Allowed value is the label of the column header for the protein column (e.g., glytoucan_ac).

**disease** (optional)  
Identifies how to find the disease information. Possible values are
* DOID (e.g., DOID:8778) if all information in the file is associated with the disease
* Name of the column that contains the disease information (e.g., disease) in DOID
* Name of the column that contains the disease information and the mapping file that contains the mapping to DOID (e.g., file:disease:disease_name2DOID.csv). The file is a two column CSV file with the first column being column values from the data CSV and the second DOIDs. 

**anatomy** (optional)  
Identifies how to find the anatomy information (e.g. tissue, cell type). Possible values are
* Uberon ID (e.g., UBERON:0006956) if all information in the file is associated with the anatomy
* Name of the column that contains the anatomy information (e.g., tissue) in Uberon ID
* Name of the column that contains the anatomy information and the mapping file that contains the mapping to UBERON ID (e.g., file:tissue:tisue2Uberon.csv). The file is a two column CSV file with the first column being column values from the data CSV and the second Uberon IDs. 

**species** (optional)  
Identifies how to find the species information. Possible values are
* NCBI taxonmy ID (e.g., NCBI:txid9606) if all information in the file is associated with the species
* Name of the column that contains the species information (e.g., species) in NCBI taxonmy ID (e.g., NCBI:txid9606)
* Name of the column that contains the species information and the mapping file that contains the mapping to NCBI taxonmy ID (e.g., file:species:species2NCBI.csv). The file is a two column CSV file with the first column being column values from the data CSV and the second NCBI Taxonomy IDs. 