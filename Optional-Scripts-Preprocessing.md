### Parallel Feature Extraction

**Create Shards**

The feature processing step is very extensive and can take a lot of time depending on the size of the data set. In order to speed up the feature extraction process the corpus splits can be splitted further into 'shards', i.e. sub-parts of the original corpus files, such that the feature extraction can be run in parallel on the individual shards. 

In order to create the shards run 
`python shard_processing_create.py --lang LANG --lines LINES --split SPLIT --skip SKIP`<br>
* `lang`: the language of the corpus, 'de' or 'en' (needed to get the corpus from the correct subfolder of the data folder) <br>
* `lines`: number of lines, i.e. sentences, each shard file should contain; the last shard might contain less sentences <br>
* `split`: optional, which split of the corpus to split further into shards, default is 'train' <br>
* `skip`: optional, can be used to skip lines at the beginning of the original data file, e.g. if the first 1000 lines should not be included in the shard because they were already preprocessed set `--skip 1000`. If provided then the enumeration of the shards starts at 1 instead of at 0 <br>

This will create a folder data_preprocessed/[lang] in the main repository folder and create all splitted shard files in that folder. E.g. if `--split train` then files train_0.src, train_1.src, train_2.src will be created as well as the corresponding target files train_0.tgt, train_1.tgt and train_2.tgt. 

**Preprocess Shards**

If the feature extraction should not be run on the complete corpus splits in the data/[lang] folder, the following command line argument needs to be added: `--shard [shard_name]` i.e. run <br>
`python preprocess.py --config configs/[config_file].yaml --tokenizer [tokenizer_type] --shard [shard_name]`<br>
where [shard_name] can be e.g. 'train_0' to preprocess 'train_0.src' and 'train_0.tgt'

Note: when adding the --shard argument the preprocessing needs to be run individually for each file whereas without --shard, all three splits (train, validation and test) are preprocessed. Each of the files to be processed needs to be included in the data_shards/lang/ subfolder, i.e. even if only the train split is splitted into shards, the files for the test and validation split need to be moved there manually. 

**Merge Shards Back**

The simplification model needs to be trained, validated and tested on the complete corpus splits. In order to merge the preprocessed shards back into a single file again run <br> 
`python shard_processing.py --config [merge_config]` <br>
The created files will be placed in data_preprocessed/[lang] where the training function expects them to be. 

The configuration file for merging the shards should follow the [example file](https://github.com/coli-saar/rewrite_text/blob/main/additional_scripts/shard_merging_example.yaml). <br>
`features` and `lang` need to match the configuration of the preprocessing. [phase_]ids is used to specify the order in which the shard files should be concatenated. If left empty, such as for the test and the validation split, the preprocessed test.src, test.tgt, valid.src and valid.tgt files are only copied to the data_preprocessed/[lang] folder without changes. 
 

### Plot Extracted Features

You can create histogram plots to inspect the distribution of the values for each of the features. To generate the plots run <br>
`python inspect_features.py --lang [de|en] --out [directory_path_for_plots]` <br>
This will create plots for each of the different features extracted during preprocessing. For each feature there will be four plots: one for the training, validation and test data split each and one for the complete corpus. Additionally, for each feature and value combination its count in the complete corpus is printed to the console.

**Note:** The script tries to extract the features to plot from the files in the folder data_preprocessed/[lang]/dependency_frequency_length_levenshtein. 
If less features were extracted during the preprocessing step the 'FEATURES' variable at the beginning of the scripts needs to be adapted accordingly. 