# Application: mom

The **mom** application processes images from a given folder and performs three tasks.

1. Detects areas of text within an image and marks them using a multi scale approach.
2. Tries to estimate the level of graphical decorations in the image.
3. Generates a summary for the folder.

## Commandline Parameters

The **mom** application takes the following (optional) command line parameters:

-c _$config_file_: Pipeline config, see later section on configuration.

-b _$path_to_folder_: Input folder for batch processing.

-o _$octaves_ (OPTIONAL): Octaves of a [Gaussian Pyramid](https://en.wikipedia.org/wiki/Pyramid_(image_processing)#Gaussian_pyramid). The higher the value, the longer processing will take. Higher values might result in increased accuracy.

-s _$stages_ (OPTIONAL): Substages of a [Gaussian Pyramid](https://en.wikipedia.org/wiki/Pyramid_(image_processing)#Gaussian_pyramid). The higher the value, the longer processing will take. Higher values might result in increased accuracy.

-w _$window_size_ (OPTIONAL): Window size, specifies granularity of classification. The lower the value, the longer processing will take. Lower values might result in increased accuracy.

-d (OPTIONAL): Debug mode, more verbose output

## Pipeline Configuration

Pipeline parameters can either be hard-coded :-1:, or fed in via JSON :+1:.

Every pipeline step therefor has an identifier which is used to assign values.

An exemplary config file for the **mom** pipeline would look like this:

    {
        "global": {
            "mLogFile": "/dir/to/pipeline.log"
        },
        "vessel": {
            "mOctaves": 3,
            "mStages": 1,
            "mSigma": 0.04,
            "mBeta": 10,
            "mC": 1.6
        },
        "sift": {
            "mAugment": false
        },
        "text_pca": {
            "mPath": "/dir/to/pca.yml"
        },
        "text_encoding": {
            "mVocabs": ["/dir/to/cluster_0.yml", "/dir/to/cluster_1.yml", "/dir/to/cluster_2.yml"],
            "mNormStrategies": ["NORM_COMPONENT_L2", "NORM_GLOBAL_L2"],
            "mPyramidLevels": 1
        },
        "text_classifier": {
            "mClassifierFiles": ["/dir/to/trained_classifier.yml"],
            "mBinary": false
        }
    }

Looking at the different path settings one can see the three necessary files needed by the pipeline:

1. PCA data to perform dimensionality reduction
2. Cluster data to encode data
3. A trained model for classification

These three things depend on each other, once the PCA dimension has changed, cluster data and classifier model have to be retrained as well.