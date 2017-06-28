<pre>
Study
Study_pk (int)
PI_name (text)
PI_email (text)
Contact_name (text)
Contact_email (text)
Title (text)
Description (text)
Date (timestamp)
RefDOI (text) [ref to publication]

Sampleset
Sampleset_pk (int)
Study_pk (int)
Ethnicity (text) [eg “Swedish”]
Collection (text) [eg. “Swedish Twin Registry”]
SamplesetSize (int) 

Dataset
Dataset_pk (int)
Sampleset_pk (int)
Browser_uri (text)
Beacon_uri (text)
AverageSequencingDepth (float)
SequencingType (text) [eg. “WGS”]
SequencingTechnology (text) [eg. “Illumina HiSeq X”] 
SequencingCentre (text) [name of centre, eg. “NGI, SciLifeLab”]
DatasetSize (int) [number of sequences aggregated over]


Dataset_version
Dataset_version_pk (int)
Dataset_pk (int)
version (text)
ts (timestamp)
is_current (bool)
VariantCallingRef (text) [ref to method description for variant calling, t.ex. PMID or DOI]
description (text)
terms_ref (text) [ref to term description]

Dataset_file
Dataset_file_pk (int)
Dataset_version_pk (int)
name (text)
uri (text)
</pre>