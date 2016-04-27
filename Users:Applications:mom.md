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