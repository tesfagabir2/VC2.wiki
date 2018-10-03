Any operation on the VisionCloud is controlled through a config file. As there are two tasks on the project, there are two config files associated within these two tasks (classification and object detection). The config associated with the classification is explained in this section. The other config will be explained in the next session.

Config File Location: `vision_cloud/data/config_classifier.py`

For any classification task, a user has to first edit this config file before running the program. The following subsections explain all the entries in the file:

## Data Preprocessing

```python

dataset = {
        #The name of the dataset to load.
        'dataset_name': 'food',
        ##Raw Data Directory
        #'dataset_raw_dir': 's3://whr-gpo-sagemaker-testing/Vision_Data/Training/PNG_Images',
        'dataset_raw_dir': 's3://whr-gpo-sagemaker-testing/WO_Cavity_Validation/Post Corrected/',
        #'dataset_raw_test_dir': 's3://whr-gpo-sagemaker-testing/Vision_Data/ChallengeTestSet',
        #'dataset_raw_test_dir': 's3://whr-gpo-sagemaker-testing/Consumer_Test/Testing/PNG_Images',
        'dataset_raw_test_dir': 's3://whr-gpo-sagemaker-testing/WO_Cavity_Validation/Post Corrected/',
        ##Image Format
        'image_format': 'jpg',
        ##Preprocessed Data Directory
        #'dataset_preprocessed_dir': '/home/tesmeh/WHP/projects/CTO/data/cto_24/preprocessed_user_exp3',
        'dataset_preprocessed_dir': '/home/tesmeh/WHP/venvs/output_new/data',
        ##Pretrained Models Checkpoints
        'pretrained_ckpts_dir': '/home/tesmeh/WHP/projects/CTO/models/pretrained/inception_v3_2016_08_28',
        ##The filename where dataset labels are stored.
        'labels_filename': 'labels.txt',
        ##File pattern for the converted and split datasets
        'file_pattern': 'food_%s_*.tfrecord',
        ##Dataset split names
        'dataset_split_names': 'train,validation,test',
        ##Train splits file path
        #'train_split_path': '/home/tesmeh/WHP/projects/CTO/data/cto_24/preprocessed_user_exp3/list_train_images.txt',
        'train_split_path': '/home/tesmeh/WHP/venvs/output_new/data/list_train_images.txt',
        ##Validation splits file path
        #'val_split_path': '/home/tesmeh/WHP/projects/CTO/data/cto_24/preprocessed_user_exp3/list_val_images.txt',
        'val_split_path': '/home/tesmeh/WHP/venvs/output_new/data/list_val_images.txt',
        ##Test splits file path
        #'test_split_path': '/home/tesmeh/WHP/projects/CTO/data/cto_24/preprocessed_user_exp3/list_test_images.txt',
        'test_split_path': '/home/tesmeh/WHP/venvs/output_new/data/list_test_images.txt',
        'use_fixed_splits': False,
        ##Percent of testing data
        'test_percent': 1.0,
        ##Percent of validation data
        'validation_percent': 0.0,
        ##Seed for repeatability.
        'random_seed': None,
        ##The number of shards per dataset split.
        'num_shards': 10,
        ##Dataset config file
        'dataset_config_filename': 'dataset_config.json',
        ##Resize image before converting
        'resize_dim': 299, #Make it 0 if no resize is needed

        ####Data Augmentation methods#######
        ##Number of images per class
        'num_images_per_class': 0, #Make it 0 to take all images.
        #Data Augmentation methods used to balance classes
        'balance_aug_methods': 'left_right_flip,gaussian_blur,brighten,salt_and_pepper',
        #Flip_left_right
        'flip_left_right': '0.0', #[0.0, 1.0] Images to be flipped
        ##Add Gaussian Blur
        'gaussian_blur': '0.0,5.0', #Images %[0.0, 1.0], max_sigma[0.0, max_sigma)
        #Add Brightness
        'brightness': '0.0,0.5', #Images %[0.0, 1.0], max_brightness[0.0, 1.0]
        #Add Salt and Pepper Noise
        'salt_and_pepper': '0.0,1.0,0.005', #Images %[0.0, 1.0], salt_vs_pepper[0.0,1.0], max_noise[0.0,1.0]
        }

```
