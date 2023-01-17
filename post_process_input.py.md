The `post_process_input.py` should be located in the `projectx/postprocess/` folder.

The postprocess pipeline executes (`python run_postprocess.py`) in three steps:
1. Make Cipher Files
2. Make Result Files
3. Merge Report Files

## Global options
- First we need to import several Python libraries used by all postprocessing scripts.
- This part is fix and user may not change these lines.

```python
import pandas as pd
from metadata import *
import numpy as np
from datetime import date
today = date.today()
cipher_dir     = './cipher'
results_dir    = './results_'+str(today)
report_file    = '../report_'+str(today)+'.csv'
```

### Directories and files paths

We need to provide system-wide paths for

1. Path of `metadata.xlsx` file: the `postprocess` sheet of the metadata file is needed for the final results.
    - Example: `metadata_file  = '/sonas-hs/kinney/hpc/home/kooshkb/pipeline_mpsa/projectx/metadata_projectx.xlsx'`
  
2. Path of directory contains count files, e.g. `projectx/intermediate/counts` 
   - Example: `count_file_dir = '/sonas-hs/kinney/hpc/home/kooshkb/pipeline_mpsa/projectx/intermediate/counts'`

3. Path of directory contains the report files, e.g. `projectx/intermediate/reports` 
   - Example: `report_file_dir = '/sonas-hs/kinney/hpc/home/kooshkb/pipeline_mpsa/projectx/intermediate/reports'`

## Example of the `post_process_input.py` file

```python
import pandas as pd
from metadata import *
import numpy as np
from datetime import date
today = date.today()

metadata_file   = '/sonas-hs/kinney/hpc/home/kooshkb/pipeline_mpsa/projectx/metadata_projectx.xlsx'
count_file_dir  = '/sonas-hs/kinney/hpc/home/kooshkb/pipeline_mpsa/projectx/intermediate/counts'
report_file_dir = '/sonas-hs/kinney/hpc/home/kooshkb/pipeline_mpsa/projectx/intermediate/reports'

cipher_dir     = './cipher'
results_dir    = './results_'+str(today)
report_file    = '../report_'+str(today)+'.csv'
```