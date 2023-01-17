The `params.py` controls the pipeline execution and it should be inside the project folder.

## Globally used Python libraries
- First we imported several Python libraries which will be used across all the scripts in the pipeline.
- This part is fix and user should not change these lines.

```python
import sys
import os
import pandas as pd
import numpy as np
import re
import glob
from pandas.api.types import is_string_dtype
from typing import Optional, Dict, Tuple, List
import time
```


## User options

The pipeline execute in four steps:

1. `Split files`
2. `Make features files`
3. `Make count files`
4. `Merge feature files`

### Directories and files paths 

- `illumina_run_dir` 
    - The absolute path of illumina runs directory.
    - Example: `illumina_run_dir= '/sonas-hs/kinney/hpc/home/jkinney/big_data/illumina_runs'`

- `metadata_file`
   - Name of the metadata file. The `metadata.xlsx` file is preferred to be inside the project folder. However, though is not recommended, it can potentially be in any other folder. In the latter case, one should provide the full path of the file.
   - Example: `metadata_file = 'metadata_projectx.xlsx'`

### Name of generated directories during execution

- `tmp_dir`
   - The name of the temporary directory which will be created by the pipeline execution. This folder contains logs of all jobs submitted on computational nodes during pipeline.
   - Example: `tmp_dir = 'tmp'`

- `interm_dir`
   - The name of intermediate directory which will will be created inside the project folder during the pipeline execution.
   - Example: `interm_dir = 'intermediate'` 
   - Here is the structure of the intermediate directory.

```
├── intermediate
   ├── combined_feature
   ├── counts
   ├── feature
   ├── reports
   └── split_fatq 
```

### Execution modes

- `reads_per_split`
   - The `fasq.gz` files are huge with `>O(1E7)` lines. The `int` value assigned to this variable split the `fastq` files in smaller chunks with `read_per_split` lines each.
   - The optimal value depends on how many computational nodes are available and how severe is the overhead of submission, communication and gathering in each step.
   - Example:  `reads_per_split = int(1E6)`

The following options are useful for debugging purposes and/or to run the pipeline step-by-step.

**Note that since the pipeline is running step by step, if user want to start from the `Make feature` step and afterwards, the `clean_intermediate` should be `False`.**

- `clean_intermediate  = True/False`
- `make_split_files    = True/False`
- `make_features_files = True/False`
- `make_counts_files   = True/False`
- `merge_feature       = True/False`
- `clean_tmp           = True/False`
- `use_cluster = True/False`
   - `use_cluster = True` will work only on the Black and Blue cluster located at Cold Spring Harbor Laboratory.
   - `use_cluster = False` will execute pipeline on the personal machine or on single computational node.


## Example of the `params.py` file

```python
import sys
import os
import pandas as pd
import numpy as np
import re
import glob
from pandas.api.types import is_string_dtype
from typing import Optional, Dict, Tuple, List
import time

# User options

illumina_run_dir    = '/sonas-hs/kinney/hpc/home/jkinney/big_data/illumina_runs'
metadata_file       = 'metadata_projectx.xlsx'
tmp_dir             = 'tmp'
interm_dir          = 'intermediate'
reads_per_split     = int(1E6)
clean_intermediate  = True
make_split_files    = True
make_features_files = True 
make_counts_files   = True
merge_feature       = True
clean_tmp = True
use_cluster = True
```