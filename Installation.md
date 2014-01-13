# Tuner installation

## File layout

The Tuner deployment files consist of the following:

```
.
| -- run_tuner.bat
| -- run_tuner.mac.sh
| -- run_tuner.linux.sh
| -- Tuner-assembly-0.9.jar
```

* `run_tuner.bat`: Tuner startup script for windows
* `run_tuner.mac.sh`: Tuner startup script for mac
* `run_tuner.linux.sh`: Tuner startup script for linux
* `Tuner-assembly-0.9.jar`: The one and only jar file needed
* `lib/opengl`: These contain the opengl linking libraries for 
  various architectures.  Make sure that java.library.path is pointing to 
  the right one.

## Run dependencies

* Java (version 6 tested)

The startup scripts take care of setting up java with 2GB of heap space as the
default is really too small to do anything.

## Installation

Here are the steps to get Tuner running: 

1. Ensure java is installed

## Usage

There is a pre-built project for testing purposes. If you can open it and
everything draws correctly then Tuner should be at least mostly working. Here
is how to open an external project:

1. Click the 'open other' button in the project viewer.
   ![Open other button](https://github.com/torsneyt/tuner/wiki/images/open_other_button.png)
2. Go to `test_data` and click on the `test_proj` directory.
   Then click choose ![Open project dialog](https://github.com/torsneyt/tuner/wiki/images/open_test_project.png)
3. window such as the following should open ![Project viewer example](https://github.com/torsneyt/tuner/wiki/images/test_project_viewer.png)
