# Tuner installation

## Requirements

Tuner requires Java (version 6 and 7 tested).

## Installation

The Tuner package needs to be built from source using the sbt build tool.
Clone the repo and then run

    bin/sbt compile
    bin/sbt run

from the repository directory. The first line builds tuner and the second
line runs it.

## Usage

To run Tuner there is a shell script, `bin/tuner` (for Unix/Mac) and
`bin/tuner.bat` (for Windows).
The startup scripts take care of set up java with 6GB of heap space as the
default is really too small to do anything.  You can adjust this using
the `JAVA_OPTS` environment variable.

There is a pre-built project for testing purposes that you can download
[here](https://raw.github.com/gabysbrain/tuner/master/test_data/test_proj.tar.gz).
Unpack this file somewhere. If you can open it and
everything draws correctly then Tuner should be at least mostly working.  Here
is how to open an external project:

1. Click on the 'open other' button in the project browser
   ![](https://raw.github.com/gabysbrain/tuner/master/doc/images/open_other_button.png)

2. Navigate to test_data and click on the test_proj directory.  Then click
   choose
   ![](https://raw.github.com/gabysbrain/tuner/master/doc/images/open_test_project.png)

3. A window such as the following should open
   ![](https://raw.github.com/gabysbrain/tuner/master/doc/images/test_project_viewer.png)


