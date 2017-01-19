# Generating labels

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