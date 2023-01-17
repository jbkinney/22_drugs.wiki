## Get Started

The ingredients of successful run of the pipeline are:
- Illumina runs in `fastq.gz` format.
- Folder containing `params.py` and `metadata.xlsx`.
- Folder containing post-process scripts which are **fairly** general, but can be test-dependent.

### Quickstart tutorial

- The structure of the package is shown bellow:

```
.
├── LICENSE
├── projectx
│   ├── metadata_projectx.xlsx
│   ├── params.py
│   ├── postprocess
│      ├── make_ciphers.py
│      ├── make_reports.py
│      ├── make_results.py
│      ├── metadata.py
│      ├── post_process_input.py
│      ├── run_postprocess.py
│      └── utils.py
├── README.md
├── run_pipeline.py
└── src
    ├── count_features.py
    ├── __init__.py
    ├── make_counts_files.py
    ├── make_features_files.py
    ├── merge_features.py
    ├── metadata.py
    ├── parse_features.py
    ├── pipeline_report.py
    ├── split_fastq.py
    └── utils.py
```

- `projectx` is the folder in which all the intermediate and final reports and results files will be generated.

- In the `postprocess` subfolder, `utils.py` and `metadata.py` scripts should be copied from the `src/` folder.

#### How to run the code:

1. In the parent directory run the following command:

```bash
python run_pipeline.py projectx
```

If all flags in `params.py` is set to be `True` the intermediate folder will be generated in the `projectx` folder.

```
├── projectx
│   ├── intermediate
│   │   ├── combined_feature
│   │   ├── counts
│   │   ├── feature
│   │   ├── reports
│   │   └── split_fatq
│   ├── metadata_projectx.xlsx
│   ├── params.py
│   └── tmp
```

- The intermediate folder:
    - Since the `fastq.gz` files are huge, we split them in pieces based on their **`LID`** numbers to be analyzed on several computational nodes simultaneously `-> spilt_fastq` folder.
    - Each computational node will read its own split file and find the features (barcode, splicing site, junctions etc) `-> features` folder.
    - Parsing features will result in some high level statistics for each split file in `reports` folder.
    - The features will be counted based on their `sample_name` and `-> count` folder.
    - Finally, *(quite optional)*, the features files are merged together in the `combined_feature` folder.

- The task on the computational nodes are submitted with `qsub` and the possible error and the report of execution for debugging purposes will be in `tmp` folder.


2. In the postprocess folder run the following bash command:

```bash
python run_postprocess.py
```

The above command will make the `cipher` and `results_{date}` folders.

```
├── postprocess
│   ├── cipher
│   ├── make_ciphers.py
│   ├── make_reports.py
│   ├── make_results.py
│   ├── metadata.py
│   ├── post_process_input.py
│   ├── results_2020-05-01
│   │   ├── results.smn2_lib1.txt
│   │   └── results.smn2_lib2.txt
│   ├── run_postprocess.py
│   └── utils.py
```

- `cipher` folders include all matching features for each `sample_name`
- `results_{date}` folder is the final output of the pipeline. It includes final results for each sample name should be used for the kinetics and machine learning analysis. The `_{date}` flag is added to keep track of the date postprocessing has been executed.
- Finally in the `projectx` folder, the `report_{date}.csv` file will be generated, including the total number of lines and successful counts based on the LID and sample names for entire pipeline execution.
