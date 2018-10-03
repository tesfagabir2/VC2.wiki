Any operation on the VisionCloud is controlled through a config file. As there are two tasks on the project, there are two config files associated within these two tasks (classification and object detection). The config associated with the classification is explained in this section. The other config will be explained in the next session.

Config File Location: `vision_cloud/data/config_classifier.py`

Before you start editing the config, input dataset/images are stored in a directory in which each subdirectory will be the class name.

For example, if your dataset is stored in `images` directory, and you have three classes (`class1`, `class2` and `class3`), then the images for each class are saved in `images/class1`, `images/class2` and `images/class3`. 

For any classification task, a user has to first edit this config file before running the program. The following subsections explain all the entries in the file:

## Data Preprocessing: 

This part configures the information about the input dataset, dataset splits, and augmentation. The format is as follows:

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