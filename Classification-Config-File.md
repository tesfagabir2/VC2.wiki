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
