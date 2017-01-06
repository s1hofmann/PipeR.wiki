# Application: optimize

Crossvalidation is performed in order to estimate a classifier's hyperparameters.

It should be run before the actual training process and requires two things:

1. Data (images)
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
                                                                                  
Afterwards, gen\_labels.py accepts the following optional parameters:
    
    --positives folder1 folder2 ... folderX: A list of directories containing positive samples
    --negatives folder1 folder2 ... folderX: A list of directories containing negative samples    
    --folders folder1 folder2 ... folderX: A list of folders containing both positive and negative samples    
    --prefix prefix1 prefix2 ... prefixX: A list of prefixes, which indicate negative samples

If both positive and negative folders are specified, a labelfile will be generated taking these folders as input.
A possibly given --folders option will be neglected in this case.
If neither of the two folders, or just one of them is given, but a --folders option, these folders will be used.

Given all the needed parameters, the tool will create a labelfile containing absolute path to input files and either a 1 for positive samples, or a -1 for negative samples. 
This labelfile will be used as input to the *train* and *optimize* commands.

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
                                                                                                                                  
It is mandatory for you to pass a config file and an image label file to the optimize command, as well as a feature extraction method and a learning algorithm.
                                                                                                                                  
Optionally, you can also hook the pipeline up with a certain feature detection method, add a generic mask for feature extraction, specify an encoding or apply dimensionality reduction.

### Example config file *training.json*:

    {
       	"global" : 
	{
		"mDebugMode" : false,
		"mDescriptorDir" : "./descriptors",
		"mDescriptorLabelFile" : "./descriptors/labelfile.dat",
		"mLogFile" : "./trained_cl.log",
		"mMaxDescriptors" : 15000,
		"mPipeLineMode" : 0,
		"mRebuildClusters" : false,
		"mRebuildDescriptors" : false,
		"mRebuildPca" : false
	},
	"pca" : 
	{
		"mComponents" : 64,
		"mEpsilon" : 0.0001,
		"mPath" : "./pca_data/pca_data.yml",
		"mWhitening" : true
	},
	"sgd" : 
	{
		"mClassifierFiles" : 
		[
			"./classifiers/trained_cl.yml"
		],
		"mEpsilon" : 0.0001,
		"mLambdas" : 
		[
			1.0000000000000001e-05,
			9.9999999999999995e-07,
			9.9999999999999995e-08
		],
		"mLearningRates" : 
		[
			0.10000000000000001,
			0.20000000000000001,
			0.29999999999999999,
			0.40000000000000002,
			0.5,
			0.59999999999999998,
			0.69999999999999996,
			0.80000000000000004,
			0.90000000000000002,
			1.0
		],
		"mLoss" : 
		[
			"hinge"
		],
		"mMaxIterations" : 100000,
		"mMultipliers" : 
		[
			1.0,
			2.0,
			3.0,
			4.0,
			5.0,
			6.0,
			7.0,
			8.0,
			9.0,
			10.0
		],
		"mPlattScale" : true
	},
	"sift" : 
	{
		"mAugment" : false,
		"mBestFeatures" : 0,
		"mContrastThresh" : 0.040000000000000001,
		"mEdgeThresh" : 10,
		"mOctaves" : 3,
		"mSigma" : 1.6000000000000001
	},
	"vessel" : 
	{
		"mBeta" : 25,
		"mC" : 0.5,
		"mOctaves" : 3,
		"mSigma" : 1,
		"mStages" : 3,
		"mThreshold" : 0.29999999999999999
	},
	"vlad" : 
	{
		"mClusters" : 64,
		"mIterations" : 1000,
		"mNormStrategie" : 
		[
			"NORM_COMPONENT_L2",
			"NORM_GLOBAL_L2"
		],
		"mPyramidLevels" : 0,
		"mVocabs" : 
		[
			"./cluster_data/cluster_0.yml",
			"./cluster_data/cluster_1.yml",
			"./cluster_data/cluster_2.yml",
			"./cluster_data/cluster_3.yml",
			"./cluster_data/cluster_4.yml"
		]
	}
    }

## Crossvalidation

The learning algorithm used in this software provides four tweakable parameters. 
By performing a crossvalidation, these values can be optimized to achieve better classification results.

An examplary call to optimize a classifier could look like this:

    ./piper optimize -conf training.json -labels ~/image_data/training_labels.dat -fex sift --fdet sift --fmask vessel --red pca --enc vlad -learn sgd

The call to perform a crossvalidation basically just requires one to change the application from *train* to *optimize*.
Given arrays of parameters for __mLambda__, __mLearningRate__, __mLoss__ and __mMultiplier__, the crossvalidation will performm an exhaustive search over the grid of all possible combinations of parameters. 
Possible values for the __mLoss__ value are: ["hinge", "hinge2", "l1", "l2", "log"].

To estimate the best parameters, the provided training data will be split in *k* separate datasets, each providing training data and a separate split for testing.
This procedure is called a __k-fold crossvalidation__, where the parameter k is specified in the config file using the *mFolds* parameters.
If the parameter is left out, a default value of 5 is used.

Once the parameters which achieve the best result have been estimated, the application will update the provided JSON config file.
In the following, a classifier can be trained on the whole dataset by changing the application back to *train*.

    ./piper train -conf training.json -labels ~/image_data/training_labels.dat -fex sift --fdet sift --fmask vessel --red pca --enc vlad -learn sgd