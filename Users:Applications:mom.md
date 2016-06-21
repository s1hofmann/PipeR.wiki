# Application: mom

The **mom** application processes images from a given folder and performs three tasks.

1. Detects areas of text within an image and marks them using a multi scale approach.
2. Tries to estimate the level of graphical decorations in the image.
3. Generates a summary for the folder.

## Commandline Parameters

The **mom** application takes the following (optional) command line parameters:

-c _$config_file_: Pipeline config, see later section on configuration.

-b _$path_to_folder_: Input folder for batch processing.

-octaves _$octaves_ (OPTIONAL): Octaves of a [Gaussian Pyramid](https://en.wikipedia.org/wiki/Pyramid_(image_processing)#Gaussian_pyramid). The higher the value, the longer processing will take. Higher values might result in increased accuracy.

-stages _$stages_ (OPTIONAL): Substages of a [Gaussian Pyramid](https://en.wikipedia.org/wiki/Pyramid_(image_processing)#Gaussian_pyramid). The higher the value, the longer processing will take. Higher values might result in increased accuracy.

-window _$window_size_ (OPTIONAL): Window size, specifies granularity of classification. The lower the value, the longer processing will take. Lower values might result in increased accuracy.

-step _$step_size_ (OPTIONAL): Step size, also influences granularity of classification. The lower the value, the longer processing will take. Lower values might result in increased accuracy.

-thresh _$threshold_ (OPTIONAL): Classification threshold. Floating point classification threshold in range [0,1]. This threshold defaults to 0.5, increasing it might reduce false positives, but could also introduce false negatives. Lowering it will do it just the other way round. Try for your self.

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
        "deco_pca": {
            "mPath": "./deco/rpca.yml"
        },
        "text_encoding": {
            "mVocabs": ["/dir/to/cluster_0.yml", "/dir/to/cluster_1.yml", "/dir/to/cluster_2.yml"],
            "mNormStrategies": ["NORM_COMPONENT_L2", "NORM_GLOBAL_L2"],
            "mPyramidLevels": 1
        },
        "deco_encoding": {
            "mVocabs": ["./deco/cluster_0.yml", "./deco/cluster_1.yml", "./deco/cluster_2.yml"],
            "mNormStrategies": ["NORM_COMPONENT_L2", "NORM_GLOBAL_L2"],
            "mPyramidLevels": 1
        },
        "text_classifier": {
            "mClassifierFiles": ["/dir/to/trained_classifier.yml"],
            "mBinary": false
        },
        "deco_classifiers": {
            "mClassifierFiles": ["./deco/niveau1.yml","./deco/niveau2.yml","./deco/niveau3.yml","./deco/niveau4.yml"],
            "mBinary": false 
        }
    }

Looking at the different path settings one can see the three necessary files needed by the pipeline:

1. PCA data to perform dimensionality reduction
2. Cluster data to encode data
3. A trained model for classification

These three things depend on each other, once the PCA dimension has changed, cluster data and classifier model have to be retrained as well.

## Execution

A simple call to run the **mom** application could look like this:

    user@machine:~/pipeline_build>./pipeline_framework mom -c /path/to/config.json -b /path/to/input/folder

## Result

After the application has finished there will be a new file **summary.xml** in the input directory which summarizes the directory content.

    <?xml version='1.0' encoding='UTF-8'?>
    <summary folder="$folder_name">
    <file filename="$image_name">
        <width>2023</width>
        <height>1746</height>
        <niveau>4</niveau>
        <object>
             <bbox>1,2,3,4</bbox>
        </object>
    </file>
    <file filename="$image_name">
        <width>847</width>
        <height>905</height>
        <niveau>4</niveau>
    </file>
    </summary>