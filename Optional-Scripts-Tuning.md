### Tune Learning Rate

The parameter_tuning.py script can be used to create a number of configuration files with different learning rates for the tuning of the learning rate.

`python parameter_tuning.py --n [number configurations] --lr [start lr] --step [stepsize] --run [True|False] --exp [start ID]`
* `number configurations`: number of configuration files to create
* `start lr`: the smallest learning rate
* `stepsize`: step size for increasing the learning rate for each configuration 
* `run`: optional, if provided and set to 'True' then an .sh script gets created that can be run to train a model for each of the created config files one after the other
* `exp`: optional, experiment ID for first created configuration file; default=0

Running this command will create as many configuration files as specified by `number configurations`. They will be saved to the folder 
`./configs/parameter_tuning` which will be created automatically. The files are named "preprocess_train_generate_LANG[exp_ID].yaml" where exp_ID starts at 0 or at the ID provided as `--exp`argument. 

The learning rate in the first config file will be `start lr`, and increase by `stepsize` from file to file, i.e. the n-th created config file contains the learning rate `start_lr + n * stepsize`. 

All other parameters are kept the same in all configuration files and can be set at the beginning of the parameter_tuning.py script. 

**Note**: depending on the OS there might be an issue with the new line character at the end of each command in the .sh files created. 

### Evaluation Results

To get an overview .csv table for the evaluation results of different trained models the following script can be used: 

`python evaluation_overview.py--out [overview file] --exps [list of exp ids]`
* `overview file`: path to the file that gets created, should be a .csv file 
* `list of exp ids`: optional, list of all IDs of the experiments that should be included in the overview table, if not provided then all the results from the experiments corresponding to all configuration files in ./configs/parameter_tuning are used

The first line includes the column names, then each line corresponds to one experiment run and lists all training parameters from the config file that was used for training and all evaluation results from the evaluation.txt file that was created during training. 

**Note on directory structures**: The script reads the configuration files from the folder ./configs/parameter_tuning (i.e. the folder created by parameter_tuning.py), extracts the experiment ID from the file name and reads evaluation.txt file from the folder ./experiments/[experiment ID]/checkpoints. 