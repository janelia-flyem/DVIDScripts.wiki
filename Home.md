## Summary
This project is a collection of useful python scripts to work with certain datatypes in DVID.

## Index
**Data Importing Tools**
* **load_dvid_synapses_batch.py** is a script that accepts a raveler annotation-synapse json file and loads the synapses (tbars and psds) as elements into an annotation datatype in DVID. Scripts loads data in batches to reduce chances of timing out its connection with DVID.
* **dvid_annotation_migration.py** is a script that takes annotation elements in a region specified in one DVID annotation datatype and copies it into another DVID annotation datatype.

**Data Exporting Tools**
* **export_dvid_synapses.py** is a script that will export DVID annotation synapse elements into raveler annotation-synapse json format.

**Update Data Scripts**
* **update_annot_syn_bodyID_batch.py** script that will update raveler annotation synapse files with bodyIDs from DVID.
* **update_bookmarks_bodyID.py** script that will update raveler annotation bookmark files with bodyIDs from DVID.
* **generate_body_synapses_dvid.py** script that will update body_synapse data using synapses loaded onto DVID (annotations data type) for use with the body sequencer.
