## Pipeline Environment Setup
To setup your own environment, do the following steps:

1. Create a new virtual environment if needed:
    
    `virtualenv -p python3 venv`

2. Switch to your virtual environment:

    `source venv/bin/activate`

3. Install all the required packages.
    
    a. If you want to install tensorflow-gpu, copy the following commands to `~/.bashrc` file:
    
      `export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/local/cuda/lib64:/usr/local/cuda-9.0/extras/CUPTI/lib64"`
      
      `export CUDA_HOME=/usr/local/cuda`
      
      Then run the following command to install the packages
      
      `pip install -r requirements_gpu.txt`
    
    b. If you want to run the tensorflow-cpu, simply run the following command:
      
      `pip install -r requirements.txt`
    
4. Install the `whp` project:

    `python setup.py develop`

5. Download the pretrained models from github.

    `git clone https://github.com/tensorflow/models.git`

    Here we use the [tensorflow slim](https://github.com/tensorflow/tensorflow/tree/master/tensorflow/contrib/slim) models that are located in `models/research/slim` subdirectory.

6. If you want to use the models globally (from any directory), add their path to `PYTHONPATH` environment variable. For example, if the models are located in `/home/test/models/research/slim`, you can add it as follows:

    `export PYTHONPATH="$PYTHONPATH:/home/test/models/research/slim"`

    N.B: If you want to add the path permanently, add the above statement to `~/.bashrc` file.