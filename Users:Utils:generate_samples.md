# generate\_samples

generate\_samples is a little Python scripts which aids the process of generating training samples for text classification.

It parses a mom annotation file and uses its information to randomly sample snippets of text / non-text images.

The following section describes the parameters and the util's usage.

## Parameters

    --annotation_file ANNOTATION_FILE: Annotation file to parse.
                        
    --pos_folder POS_FOLDER: Folder to store text samples.

    --neg_folder NEG_FOLDER: Folder to store non-text samples.

    --working_dir WORKING_DIR: Annotation files may contain relative paths which may need an additional working directory.

    --width WIDTH: Sample width. Keep this size when classifying. (128 might be a good value to start.)
    --height HEIGHT: Sample height. Keep this size when classifying. (128 meight be a good value to start.)

## Requirements

- OpenCV3
- NumPy

The utility requires an OpenCV3 installation, including its Python bindings. (No matter if version 2.x or 3.x).

It also makes use of NumPy, which should be installed using a tool like `pip` or others.

After samples have been generated, a label file needs to be generated using the [generate_labels](https://github.com/s1hofmann/PipeR/wiki/Users:Utils:generate_labels) utility.