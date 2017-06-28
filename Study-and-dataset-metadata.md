<pre>
**Study**
Study_pk (int)
PI_name (text)
PI_email (text)
Contact_name (text)
Contact_email (text)
Title (text)
_Description (text) <optional>_
Date (timestamp)
_RefDOI (text) [ref to publication] <optional>_

**Sampleset**
Sampleset_pk (int)
Study_pk (int)
_Ethnicity (text) [eg “Swedish”] <optional>_
_Collection (text) [eg. “Swedish Twin Registry”] <optional>_
SamplesetSize (int) 

Dataset
Dataset_pk (int)
Sampleset_pk (int)
Browser_uri (text)
Beacon_uri (text)
_AverageSequencingDepth (float) <optional>_
_SequencingType (text) [eg. “WGS”] <optional>_
_SequencingTechnology (text) [eg. “Illumina HiSeq X”] <optional>_ 
_SequencingCentre (text) [name of centre, eg. “NGI, SciLifeLab”] <optional>_
DatasetSize (int) [number of sequences aggregated over]


**Dataset_version**
Dataset_version_pk (int)
Dataset_pk (int)
version (text)
ts (timestamp)
is_current (bool)
_VariantCallingRef (text) [ref to method description for variant calling, t.ex. PMID or DOI] <optional>_
_description (text) <optional>_
terms_ref (text) [ref to terms description]

**Dataset_file**
Dataset_file_pk (int)
Dataset_version_pk (int)
name (text)
uri (text)
</pre>