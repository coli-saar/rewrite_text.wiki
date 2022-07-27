### Tune Learning Rate

`python parameter_tuning.py --n [number configurations] --lr [start lr] --step [stepsize] --run [True|False] --exp [start ID]`
* `number configurations`: number of configuration files to create
* `start lr`: the smallest learning rate
* `stepsize`: step size for increasing the learning rate for each configuration (i.e. largest learning rate will be start_lr + stepsize*number_configurations)
* `run`: optional
* `exp`: optional

### Evaluation Results

`python evaluation_overview.py--out [overview file] --exps [list of exp ids]`
* `overview file`: path to the file that gets created, should be a .csv file 
* `list of exp ids`: optional, list of all IDs of the experiments that should be included in the overview table, if not provided then all the results from all experiments in the experiments folder are used 