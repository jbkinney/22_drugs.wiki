For any dataset, user needs to provide the metadata file which should be in the Microsoft Excel (spreadsheets with `xlsx` extension) format.

In this page we will discuss each sheet in the metadata file separately, and we will provide some additional notes for common failures. The metadata file called `metadata.xlsx` through the documentation. However, the name can be specified in `params.py` file (see [params.py](../params.py)).

## Table of Contents

* [Sheets](#sheets)
  * [LIDs sheet](#LIDs-sheet)
  * [samples sheet](#samples-sheet)
  * [reads sheet](#reads-sheet)
  * [postprocess sheet](#postprocess-sheet)

* [Common issues](#common-issues)

## Sheets
The `metadata.xlsx` requires `LIDs, samples, reads` and `postprocess` sheets.

### LIDs sheet
The structure of `LIDs` sheet is as follows:

| LID  | USE | read1_file  | read2_file  | date  | description |
|--:|--:|--:|--:|--:|--:|
|`int`|`bool`|`str`|`str`|`str`|`str`|

#### Description of columns:

`LID`:
   - type: `int`
   - The integer number assigned to each group of files to be processed. The Illumina runs files are usually in the `{LID}_description_read_.fastq.gz` format.

`USE`:
   - type: `bool`
   - The boolean values `FALSE` or `TRUE` can be assigned to this column. If `USE = FALSE` the corresponding `LID` will be ignored completely.

`read1_file`:
   - type: `str`
   - The name of the read1 file in the `illumina_runs` directory.
   - Example: `304987001_smn2_ssbc_R1.fastq.gz`

`read2_file`:
   - type: `str`
   - The name of the read2 file in the `illumina_runs` directory, if read2 file exists and user want to consider it.
   - Example: `304987001_smn2_ssbc_R2.fastq.gz`

`date`:
   - type: `str` *optional*
   - The date which the `fastq` files corresponding to the `LID` are delivered to the laboratory.

`description`:
   - type: `str`
   - The high level description of the data.
   - Example: `smn2_5sslib_ssbc`:
      - `smn2`: gene
      - `5sslib`: exon 5' splicing
      - `ssbc`: The read files corresponding to the current `LID` contain splicing sites and barcodes.

### samples sheet

The structure of the `samples` sheet is as follows:

| sample | LID | barcode | use_read1 | read1 | use_read2 | read2 | features |
|:-:|--:|--:|--:|--:|--:|---|---|
| `str` | `int`  | `str`  | `bool`  | `str`  | `bool`  | `str`  | `str`, `str`, ... |


#### Description of columns:

`sample`:
   - type: `str`
   - The **unique** name for specific `barcode` in each `LID`.
   - Example:

| sample  | LID  | barcode  |
|---|--:|--:|
| `smn2_5sslib_ssbc_lib1` | `304987` | `TAAGTGGCGC` |
| `smn2_5sslib_ssbc_lib2` | `304987` | `ATGCTCAGTA` |

`LID`:
   - type: `int`
   - Same as the `LID` column in `LIDs` sheet.

`barcode`:
   - type: `str`
   - The barcode which the possible matched sequences are tagged with.
   - Example: `TAAGTGGCGC`

`use_read1`:
   - type: `bool`
   - The boolean value `FALSE` or `TRUE`.

`read1`: 
   - type: `str`
   - The name which we will assign for each sample. This name will dictate which regular expression need to be used from the `reads` sheet to parse the features.

`use_read2`:
   - type: `bool`
   - The boolean value `FALSE` or `TRUE`

*Why we added `use_read1` and `use_read2` columns:*
   - In this way we can decide which files to be used **after** splitting all the `fastq` files. This column is useful if we are not interested in using read2 files.

`read2`: 
   - type: `str`
   - The name which we will assign to each sample. This name will dictate which regular expression need to be used from the `reads` sheet to parse the features.

`feature`:
   - type: `str`, `str`, ...
   - The comma separated features we are looking to parse.
   - Example: `ss, bc` or `bc`.
      - `ss`: splicing site.
      - `bc`: barcode.
      - `jct`: junction.

### reads sheet

The structure of the `reads` sheet is as follows:

| read  | regex  | sequence  |
|---|--:|--:|
| `str`  | `str`  | `str`  |

#### Description of columns:

`read`:
   - type: `str`
   - The name provided in the read column is corresponding to `read1` and `read2` columns in the `samples` sheet. For every unique `read` names assigned in the `sample` sheet we need to provide one row of information in the `reads` sheet. The `read` column will decide how the features are going to be parsed.

`regex`:
   - type: `str`
   - The regular expression in Python format. 
   - Example: `.*CTTAAATTAA(?P<ss>.{9})CTGCCAGCAT.*GCATTCTAGA(?P<bc>.{20})GCGGCCGC.*`

`sequence`:
   - type: `str`
   - This column will be processed during the very first step of the pipeline to validate that the regular expressions are provided correctly. This column includes toy sequences which are feature of interests is available and correct `regex` value will find it.
   - Example: `GTGCTCACATTCCTTAAATTAANNNGYNNNNCTGCCAGCATGCAGGTGGATGCACATGATGACATAATCACCTGCATTCTAGANNNNNNNNNNNNNNNNNNNNGCGGCCGCGCGCCACTTAAGATCGGAAGAGCGGTTCAGCAGGAATGC`

### postprocess sheet
This sheet will be read during the postprocess step and is independent of the main pipeline execution.
 
The structure of the `postprocess` sheet is as follows:

| experiment  | sample_type  | file  |
|---|--:|--:|
| `str`  | `str`  | `str`  |

#### Description of columns:

`experiment`:
   - type: `str`
   - The name which we want to call each of the collection of samples.
   - Example: `smn2_lib1`

`sample_type`:
   - type: `str`
   - For each experiment we need to provide the `sample_type = cipher` for the file corresponding to the splicing and barcode feature extraction, `ss,bc`. The rest of the `sample_type` rows can have any name. However, we recommend to assign the name which is related to the sample name.
   - Example:
       - For `smn2_5sslib_ssbc_lib1` in samples sheet, `experiment = smn2_lib1` and `sample_type = cipher`.
       - For `smn2_lib1_RNA_e7in` in sample sheet, `experiment = smn2_lib1` and `sample_type = RNA_e7in`.

`file`:

   - type: `str`
   - The directory which the cipher files are generated during postprocessing step. The path to the files can be global, e.g. output of `pwd+name_of_the_cipher_file` or can be relative path corresponding to the postprocess folder.

*Note that this sheet can practically be filled after the main pipeline and Make Cipher Files in post-processing steps are both finished.*

## Common issues

- The hidden UNICODE characters can give the wrong results or crash the pipeline. It can happen due to copy-paste across different operating systems (Windows/Unix) or using different versions of the Microsoft Excel or free office software.