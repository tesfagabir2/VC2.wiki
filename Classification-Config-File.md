Any operation on the VisionCloud is controlled through a config file. As there are two tasks on the project, there are two config files associated within these two tasks (classification and object detection). The config associated with the classification is explained in this section. The other config will be explained in the next session.

Config File Location: `vision_cloud/data/config_classifier.py`

Before you start editing the config, input dataset/images are stored in a directory in which each subdirectory will be the class name.

For example, if your dataset is stored in `images` directory, and you have three classes (`class1`, `class2` and `class3`), then the images for each class are saved in `images/class1`, `images/class2` and `images/class3`. 

For any classification task, a user has to first edit this config file before running the program. The following subsections explain all the entries in the file:

## Data Preprocessing 

This part configures the information about the input dataset, dataset splits, and augmentation. Once the config entries are filled, we can run the following command to preprocess the data and make data splits:

`python cloud_vision.app`

The format is as follows:

```python
dataset = {
        'dataset_name': 'food',
        #'dataset_raw_dir': '/path/to/images',
        'dataset_raw_test_dir': '/path/to/images',
        'image_format': 'jpg',
        #'dataset_preprocessed_dir': '/path/to/preprocessed/tfrecord/data',
        'pretrained_ckpts_dir': '/path/to/pretrained/ckpts/dir',
        'labels_filename': 'labels.txt',
        'file_pattern': 'food_%s_*.tfrecord',
        'dataset_split_names': 'train,validation,test',
        'train_split_path': '/path/to/train/data/split',
        'val_split_path': '/path/to/validation/data/split',
        'test_split_path': '/path/to/test/data/split',
        'use_fixed_splits': False,
        'test_percent': 1.0,
        'validation_percent': 0.0,
        'random_seed': None,
        'num_shards': 10,
        'dataset_config_filename': 'dataset_config.json',
        'resize_dim': 299,
        'num_images_per_class': 0,
        'flip_left_right': '0.0',
        'gaussian_blur': '0.0,5.0',
        'brightness': '0.0,0.5',
        'salt_and_pepper': '0.0,1.0,0.005',
}
```
The description of for each entry is given in the following table.

| Option | Data Type | Possible Values | Sample | Description |
| ------ | --------- | --------------- | ------ | ----------- |
| `dataset_name` | `string` | Any | `food` | Name of the dataset |
| `dataset_root_dir` | `string` | Any | `/home/test/data/` | Dataset root full path |
| `dataset_raw_dir` | `string` |  | `/home/test/data/PNG_Images/` | Raw/unpreprocessed images path |
| `dataset_preprocessed_dir` | `string` | Any | `/home/test/data/preprocessed/` | Preprocessed images path |
| `image_format` | `string` | {png, jpg} | `png` | Format of images (png, jpg, etc.) |
| `pretrained_ckpts_dir` | `string` | Any | `/home/test/model/pretrained/` | Pretrained model checkpoint path |
| `labels_filename` | `string` | Any | `labels.txt` | Class Labels filename |
| `file_pattern` | `string` | Any | `food_%s_*.tfrecord` | TFRecord filenames pattern |
| `dataset_split_names` | `string` | `train,validation,test` | `train,validation,test` | Comma separated dataset splits |
| `test_percent` | `float` | `0.0<=x<=1.0` | `0.1` | Test dataset split percentage |
| `validation_percent` | `float` | `0.0<=x<=1.0` | `0.1` | Validation split percentage |
| `random_seed` | `int` | Any including `None` | 1 | Random number used to split dataset. If `None`, it takes random seed |
| `num_shards` | `int` | Any | 10 | Number of shards per dataset split |
| `dataset_config_filename` | `string` | Any | `dataset_config.json` | Dataset config filename |
| `resize_dim` | `int` | `x>=0` | `299` | Resize Dimension of images while keep aspect ratio |
| `num_images_per_class` | `int` | `x>=0` | 1000 | Number of images per class. If `0`, it takes all the images |
| `flip_left_right` | `string` | Any | `0.5` | Flip left-right augmentation and comma-separated parameter (Percentage of images flipped)|
| `gaussian_blur` | `string` | Any | `0.1,5.0` | Gaussian blur augmentation and comma-separated parameters (Percentge of images blurred and `max_sigma` value) |
| `brightness` | `string` | Any | `0.2,0.5` | Brightness augmentation and comma-separated parameters (Percentage of images brightened and `max_brightness` value) |
| `salt_and_pepper` | `string` | Any | `0.1,0.5,0.005` | Salt and pepper noise augmentation and comma-separated parameters (% of images, `salt_vs_pepper` ratio and `max_noise` values) |

## Model Retraining
This section of the config contains the information related with classification model retraining. Once all the appropriate information is entered, then we can run the model retraining as follows:

`python cloud_vision.app --retrain`

```python
retrain = [
        {
            'num_clones': 1,
            'clone_on_cpu': False,
            'train_dir': '/path/to/train/dir',
            'dataset_dir': '/path/to/preprocessed/dataset/dir',
            'dataset_name': 'dataset_name',
            'dataset_split_name_train': 'train',
            'dataset_split_name_val': 'validation',
            'model_name': 'model_name',
            'checkpoint_path': /path/to/pretrained/model/checkpoint,
            'checkpoint_url': 'url for a pretrained checkpoint',
            'checkpoint_exclude_scopes': 'comma separated scopes to be excluded from retraining',
            'trainable_scopes': 'Scopes to be trained', # Comment this to train all nodes
            'train_image_size': 299,
            'batch_size': 64,
            'max_number_of_steps': 100,
            #'saver_max_to_keep': 10, #Comment out to keep all checkpoints
            'log_every_n_steps': 10,
            'save_summaries_secs': 100,
            'save_interval_secs': 100,
            'per_process_gpu_memory_fraction': 0.95,
            'add_image_summaries': False,
            'run': True
            },
        ]
```
Each entry above is explained in the table below:

| Option | Data Type | Possible Values | Sample | Description |
| ------ | --------- | --------------- | ------ | ----------- |
| `num_clones` | `int` | `x>=1` | 4 | Number of clones for distributed retraining |
| `clone_on_cpu` | `bool` | {True, False} | `True` | Whether cloning is done on CPU/GPU |
| `train_dir` | `string` | Any | `/home/test/models/retrained/train/` | Path where the retrained model checkpoints are saved |
| `dataset_dir` | `string` | Any | `/home/test/data/preprocessed/` | Location of the input dataset for retraining |
| `dataset_name` | `string` | Any | `food` | Dataset name as described in the `dataset` section |
| `dataset_split_name_train` | `string` | {train, validation, test} | `train` | Dataset split used for model retraining |
| `dataset_split_name_val` | `string` | {train, validation, test} | `validation` | Dataset split used for model validation |
| `model_name` | `string` | Any | `inception_v3` | Model name |
| `checkpoint_path` | `string` | Any | `/home/test/models/pretrained/` | Checkpoint path where it can be used as a warm start |
| `checkpoint_url` | `string` | Any | http://download.tensorflow.org/models/inception_v3_2016_08_28.tar.gz | Pretrained model checkpoint url |
| `checkpoint_exclude_scopes` | `string` | Any | `InceptionV3/Logits,InceptionV3/AuxLogits` | Comma separated model nodes not to be restored |
| `trainable_scopes` | `string` | Any | `InceptionV3/Logits,InceptionV3/AuxLogits` | Comma separated model nodes that are retrained. If commented out, all trainable nodes are used |
| `batch_size` | `int` | `x>=1` | `32` | Image batch size |
| `max_number_of_steps` | `int` | `x>=1` | `10000` | Maximum number of steps to be retrained |
| `saver_max_to_keep` | `int` | `x>=1` | `5` | Number of checkpoints to be saved. If commented out, all checkpoints are saved |
| `log_every_n_steps` | `int` | `x>=1` | `10` | Number of steps where model results are logged to standard output |
| `save_summaries_secs` | `int` | `x>=0` | `30` | Interval(in secs) where summaries are saved to file |
| `save_interval_secs` | `int` | `x>=0` | `60` | Interval (in secs) where checkpoints are saved to file |
| `per_process_gpu_memory_fraction` | `float` | `0.0<=x<=1.0` |  | Fraction of gpu memory to be utilized during retraining |
| `add_image_summaries` | `bool` | {True, False} | `False` | Whether image summaries are saved or not |
| `run` | `bool` | {True, False} | `True` | Whether to run retraining |

## Model Evaluation
This part of the config is input an information related to the model evaluation. It also has a part that is used to export the best model graph.

Once the config is edited, the following command is used to run the model evaluation:

`python vision_cloud.app --evaluate`

```python
evaluate = [
        {
            'run_on_cpu': False,
            'dataset_dir': /path/to/preprocessed/dataset/dir,
            'dataset_name': dataset_name,
            'labels_filename': labels_filename,
            'dataset_config_filename': dataset_config_filename,
            'checkpoint_path': '/path/to/model/checkpoint',
            'eval_dir': '/path/to/eval/dir',
            'model_name': 'model_name',
            'eval_image_size': 299,
            'batch_size': 32,
            'max_num_batches': 0,

            #'dataset_split_names': 'train,validation',
            'dataset_split_names': 'validation',
            'start_checkpoint': 0,
            'dump_misclassified_val': False,
            'validate': False,

            'dataset_split_name_val': 'validation',
            'eval_metric_tag': 'Accuracy',
            'eval_mode': 'max',
            'remove_non_optimal_ckpts': False,
            'get_optimal_ckpt': False,

            'dataset_split_name_test': 'test',
            'ckpt_path_test': '/path/to/checkpoint/to/be/tested',
            'dump_misclassified_test': False,
            'test': False,
            ...
       }
]
```

The description is given in the following table:

| Option | Data Type | Possible Values | Sample | Description |
| ------ | --------- | --------------- | ------ | ----------- |
| `run_on_cpu` | `bool` | {True, False} | `False` | Whether to run the evaluation of CPU |
| `dataset_dir` | `string` | Any | `/home/test/data/preprocessed/` | Dataset location/path |
| `dataset_name` | `string` | Any | `food` | Dataset name |
| `labels_filename` | `string` | Any | `labels.txt` | Class labels filename |
| `dataset_config_filename` | `string` | Any | `dataset_config.json` | Dataset config filename |
| `checkpoint_path` | `string` | Any | `/home/test/models/retrained/` | Model checkpoint path |
| `eval_dir` | `string` | Any | `/home/models/retrained/eval/` | Evaluation results path |
| `model_name` | `string` | Any | `inception_v3` | Model name |
| `eval_image_size` | `int` | `x>0` | `299` | Evaluation image size |
| `batch_size` | `int` | `x>0` | `32` | Evaluation batch size |
| `max_num_batches` | `int` | `x>0` | 2 | Maximum number of batches to be evaluated. If `0`, all batches are used |
| `dataset_split_names` | `string` | {train,validation} | *train,validation* | Dataset split names where the models are evaluated |
| `start_checkpoint` | `int` | `x>=0` | 0 | Starting checkpoint number |
| `dump_misclassified_val` | `bool` | {True,False} | *True* | Whether to dump all validation set misclassified images info to text files |
| `validate` | `bool` | {True,False} | `True` | Whether to validate model's checkpoints |
| `dataset_split_name_val` | `string` | {train, validation, test} | `validation` | Dataset validation set split name |
| `eval_metric_tag` | `string` | {accuracy, loss, etc.} | `accuracy` | Metric used for evaluation |
| `eval_mode` | `string` | {min, max} | `max` | Mode used to evaluate different model checkpoints |
| `remove_non_optimal_ckpts` | `bool` | {True,False} | `True` | Whether to remove all non-optimal checkpoints |
| `get_optimal_ckpt` | `bool` | {True,False} | `True` | Whether to get optimal checkpoint from all the saved checkpoints |
| `dataset_split_name_test` | `string` | {train,validation,test} | `test` | Dataset test set split name |
| `ckpt_path_test` | `string` | Any | `/home/models/retrained/train/` | Path of the model to be tested. If empty string, latest checkpoint used from `checkpoint_path` |
| `dump_misclassified_test` | `bool` | {True,False} | `True` | Whether to dump all test set misclassified images info to text files |
| `test` | `bool` | {True,False} | `True` | Whether to test the final performance of the model |

## Model Graph Export and DLC Conversion

This is part of the config which is used to export and freeze a given model graph. It also enables the graph to be converted to Snapdragon Neural Processing Engine (SNPE) `dlc` format. It also has a way of creating model versioning to be used for Jenkins and model serving. Finally it may also notify a user through email after all the operation is done.

The command used to run the model export is included as part of the evaluation. So the command is the same as that of model evaluation which is:

`python vision_cloud.app --evaluate`

```python
evaluate = [
      {
            ...
            #Model Exporting
            'model_path': '', 
            'input_node_names': 'input',
            'output_node_names': 'InceptionV3/Predictions/Reshape_1',
            'freeze_batch_size': 1,
            'input_dim': '299,299,3',
            'snpe_activation_path': '/snpe/activation/script/path',
            'dlc_export_script_filename': 'dlc_export.sh',
            'dlc_export': True,
            'export': True,
            'notify': True,

            #Model Versioning
            'jenkins_dir': '/home/jenkins/model_releases/jenkins',
            'serving_dir': '/home/jenkins/model_releases/serving',
            'others_dir': '/home/jenkins/model_releases/others',
            'create_version': False,

            'run': True
       }
]
```

The description for the entries is explained in the table below:

| Option | Data Type | Possible Values | Sample | Description |
| ------ | --------- | --------------- | ------ | ----------- |
| `model_path` | `string` | Any | `/home/models/retrained/train/` | Path of the model to be evaluated. If empty string, the latest checkpoint from the `checkpoint_path` option is used |
| `input_node_names` | `string` | Any | `input` | Comma-separated input node names for the `dlc` model |
| `output_node_names` | `string` | Any | `InceptionV3/Predictions/Reshape_1` | Comma-separated output node names for the `dlc` model |
| `freeze_batch_size` | `int` | `x>0` | `1` | Batch size of the input layer for the frozen model graph |
| `input_dim` | `string` | Any | `299,299,3` | Comma-separated dimensions of the input layer for the `dlc` model |
| `dlc_export` | `bool` | {True,False} | `True` | Whether to export a model to `dlc` format |
| `export` | `bool` | {True,False} | `True` | Whether to export the model graph and its weights |
| `notify` | `bool` | {True,False} | `True` | Whether to notify by email to user when the retraining is completed |
| `jenkins_dir` | `string` | Any | `/home/test/models/jenkins/` | A path where models with versions to be used for Jenkins |
| `serving_dir` | `string` | Any | `/home/test/models/serving/` | A path where models are saved with different versions for serving |
| `others_dir` | `string` | Any | `/home/test/models/others/` | A path where all the info of a model is saved |
| `create_version` | `bool` | {True,False} | `True` | Whether to create a new model version for release |
| `run` | `bool` | {True,False} | `True` | Whether to run the whole model evaluation |


