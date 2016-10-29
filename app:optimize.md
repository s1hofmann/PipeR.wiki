# Application: optimize

Crossvalidation to estimate a classifier's hyperparameters requires two things:

1. Data
2. Labels

To create label files, there exists the *gen\_labels.py* Python script in the _utils_ folder.

## Generating labels

Labels can be generated in two ways. Either by collecting all data in a single folder, which requires that the negative samples are marked by a prefix, or by keeping separate folders for positive and negative training samples.

gen\_labels.py supports both ways.

The basic usage is as follows:

    usage: gen_labels.py [-h] [--positives POSITIVES [POSITIVES ...]]
                              [--negatives NEGATIVES [NEGATIVES ...]]
                              [--folders FOLDERS [FOLDERS ...]]
                              [--prefix PREFIX] 
                              [-f]
                              output
                                                                                  
It requires you to specify an output file which will contain the generated label information. If the file already exists, the program will notify you and exit. To override existing files, you can pass the -f command line flag.
                                                                                  
Afterwards, gen\_labels accepts the following optional parameters:
    
    --positives folder1 folder2 ... folderX: A list of directories containing positive samples
    --negatives folder1 folder2 ... folderX: A list of directories containing negative samples    
    --folders folder1 folder2 ... folderX: A list of folders containing both positive and negative samples    
    --prefix prefix1 prefix2 ... prefixX: A list of prefixes, which indicate negative samples

If both positive and negative folders are specified, a labelfile will be generated taking these folders as input.
A possibly given --folders option will be neglected in this case.
If neither of the two folders, or just one of them is given, but a --folders option, these folders will be used.

Given all the needed parameters, the tool will create a labelfile containing absolute path to input files and either a 1 for positive samples, or a -1 for negative samples. 
This labelfile will be used as input to the *train* command.

## *optimize* command

The optimize command takes several (optional) arguments:
                                                                                  
    Usage: optimize options...
    Options:
    -conf         Pipeline config.
    -labels       Label file.
    -fex          Feature descriptor. Values: (sift)
    -learn        Learning method. Values: (sgd)
    --enc OPTIONAL     Encoding Values: (vlad)
    --fdet OPTIONAL    Feature detector. Values: (sift)
    --fmask OPTIONAL   Feature mask. Values: (vessel)
    --red OPTIONAL     Dimensionality reduction. Values: (pca)
    --help OPTIONAL    Explains available command line options.
    --d OPTIONAL       Debug mode
                                                                                                                                  
It is mandatory for you to pass a config file and a label file to the optimize command, as well as a feature extraction method and a learning algorithm.
                                                                                                                                  
Optionally, you can also hook the pipeline up with a certain feature detection method, add a generic mask for feature extraction, specify an encoding or apply dimensionality reduction.

### Example config file *training.json*:

    {
        "global": {
            "mDebugMode": true,
            "mPipeLineMode": 0,
            "mDescriptorDir": "/path/to/descriptors",
            "mDescriptorLabelFile": "/path/to/descriptors/labelfile.dat",
            "mMaxDescriptors": 50000,
            "mRebuildDescriptors": true,
            "mRebuildPca": true,
            "mRebuildClusters":true 
        },
        "vessel": {
            "mOctaves": 3,
            "mStages": 3,
            "mSigma": 0.04,
            "mBeta": 10,
            "mC": 1.6
        },
        "sift": {
            "mBestFeatures": 10,
            "mOctaves": 3,
            "mContrastThresh": 0.04,
            "mEdgeThresh": 10,
            "mSigma": 1.6,
            "mAugment": false
        },
        "pca": {
            "mComponents": 64,
            "mWhitening": true,
            "mEpsilon": 0.0001,
            "mPath": "/path/to/save/cluster_data/sift_pca64_vlad64_pca_data.yml"
        },
        "vlad": {
            "mClusters": 64,
            "mIterations": 400,
            "mVocabs": ["/path/to/save/cluster_data/sift_pca64_vlad64_0.yml", "/path/to/save/cluster_data/sift_pca64_vlad64_1.yml", "/path/to/save/cluster_data/sift_pca64_vlad64_2.yml"],
            "mNormStrategie": ["NORM_COMPONENT_L2", "NORM_GLOBAL_L2"]
        },
        "sgd": {
            "mLambda": [0.0001, 0.0002, 0.0003],
            "mLearningRate": [0.0001,0.0002,0.0003],
            "mMultiplier": [1,2,3,4,5,6,7,8],
            "mClassifierFiles": ["/path/to/save/classifier/sift_pca64_vlad64_sgd_cl.yml"],
            "mFolds": 5
        }
    }

## Crossvalidation

The learning algorithm used in this software provides three tweakable parameters. 
By performing a crossvalidation, these values can be optimized to achieve better classification results.

An examplary call to optimize a classifier could look like this:

    ./pipeline_framework optimize -conf training.json -labels ~/image_data/training_labels.dat -fex sift --fdet sift --fmask vessel --red pca --enc vlad -learn sgd

The call to perform a crossvalidation basically just requires one to change the application from *train* to *optimize*.
Given arrays of parameters for __mLambda__, __mLearningRate__ and __mMultiplier__, the crossvalidation will performm an exhaustive search over the grid of all possible combinations of parameters.

To estimate the best parameters, the provided training data will be split in *k* separate datasets, each providing training data and a separate split for testing.
This procedure is called a __k-fold crossvalidation__, where the parameter k is specified in the config file using the *mFolds* parameters.
If the parameter is left out, a default value of 5 is used.

Once the parameters which achieve the best result have been estimated, the application will update the provided JSON config file.
In the following, a classifier can be trained on the whole dataset by changing the application back to *train*.

    ./pipeline_framework train -conf training.json -labels ~/image_data/training_labels.dat -fex sift --fdet sift --fmask vessel --red pca --enc vlad -learn sgd