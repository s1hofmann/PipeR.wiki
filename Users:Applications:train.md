# Application: train

Training of a classifier requires two things:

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
                                                                                  
It requires you to specify an output file which will contain the generated label information. If the file arleady exists, the program will notify you and exit. To override existing files, you can pass the -f command line flag.
                                                                                  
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

## *train* command

The train command takes several (optional) arguments:
                                                                                  
    Usage: train options...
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
                                                                                                                                  
It is mandatory for you to pass a config file and a label file to the train command, as well as a feature extraction method and a learning algorithm.
                                                                                                                                  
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
            "mLambda": 0.0001,
            "mLearningRate": 0.0001,
            "mMultiplier": 100,
            "mEpsilon": 0.0001,
            "mMaxIterations": 100000,
            "mClassifierFiles": ["/path/to/save/classifier/sift_pca64_vlad64_sgd_cl.yml"]
        }
    }

## Example training for use with *mom* application

The mom application requires 5 classifiers in total.
One for text classification and another four for the different niveaus.

An examplary call to train a text classifier could look like this:

    ./pipeline_framework train -conf training.json -labels ~/image_data/training_labels.dat -fex sift --fdet sift --fmask vessel --red pca --enc vlad -learn sgd

Training a text classifier requires good training samples. 
Positive samples should really just contain images of valid text parts, cut to the minimum possible size. 
Negative samples, on the other hand, should *not* contain any positive text parts!

Once the training is done, you could just copy the path infos over to you mom applications config file.

    "mPath": "/path/to/save/cluster_data/sift_pca64_vlad64_pca_data.yml" -> textPca section
    "mVocabs": ["/path/to/save/cluster_data/sift_pca64_vlad64_0.yml", "/path/to/save/cluster_data/sift_pca64_vlad64_1.yml", "/path/to/save/cluster_data/sift_pca64_vlad64_2.yml"] -> textEncodings section
    "mClassifierFiles": ["/path/to/save/classifier/sift_pca64_vlad64_sgd_cl.yml"] -> textClassifier section

For the different niveaus, 4 classifiers are need.

Assuming there are four folders, each containing perfectly separated images for one class, four sets of training labels have to be generated. 
Niveau classifiers are trainined in a *one-vs-rest* manner, meaning that in each of the four cases, one class is chosen to be positive, while all the remaining classes are set to be negatives.

### Example to create training labels

    gen_labels.py niveau_1_vs_rest_labels.dat --positives /path/to/niveau1 --negatives /path/to/niveau2 /path/to/niveau3 /path/to/niveau4 -f 
    gen_labels.py niveau_2_vs_rest_labels.dat --positives /path/to/niveau2 --negatives /path/to/niveau1 /path/to/niveau3 /path/to/niveau4 -f 
    gen_labels.py niveau_3_vs_rest_labels.dat --positives /path/to/niveau3 --negatives /path/to/niveau2 /path/to/niveau1 /path/to/niveau4 -f 
    gen_labels.py niveau_4_vs_rest_labels.dat --positives /path/to/niveau4 --negatives /path/to/niveau2 /path/to/niveau3 /path/to/niveau1 -f 

Once these four label files have been generated, four classifiers can be generated using this command:

    ./pipeline_framework train -conf training.json -labels /path/to/niveau_1_vs_rest_labels.dat -fex sift --fdet sift --red pca --enc vlad -learn sgd

For the first training run, the examplary *training.json* file given above can be used as it is.
To train the other niveaus, some adjustments have to be made.

After clusters and PCA data has been generated after the first run, the 

    "mRebuildPca": true,
    "mRebuildClusters":true 
    "mDescriptorLabelFile": "/path/to/descriptors/labelfile_niveauX.dat",

in the global section have to be set to false, to keep data consistent for the remaining training.
The path to the descriptors labelfile should also be changed, to allow easy re-training.
Furthermore, the path to the trained classifier has to be changed, as it would be overridden otherwise.

    "mClassifierFiles": ["/path/to/save/classifier/niveauX.yml"]

Once all four classifiers have been trained, you can again copy parts of your training config into your mom config:

    "mPath": "/path/to/save/cluster_data/deco_pca_data.yml" -> decoPca section
    "mVocabs": ["/path/to/save/cluster_data/deco_0.yml", "/path/to/save/cluster_data/deco_1.yml", "/path/to/save/cluster_data/deco_2.yml"] -> decoEncodings section
    "mClassifierFiles": ["/path/to/save/classifier/niveau1.yml", "/path/to/save/classifier/niveau2.yml", "/path/to/save/classifier/niveau3.yml", "/path/to/save/classifier/niveau4.yml"] -> textClassifier section

Once this is all done, you should be good to go using the mom application as described in the wiki.
