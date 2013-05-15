To update the ```BuildingsPy``` python package, proceed as follows:

1. In ```BuildingsPy/setup.py```, update the version number in the section
   ```python
   setup(
     name = "buildingspy",
     version = "1.1.0",
   ```
1. Update the file ```BuildingsPy/CHANGES.txt```, in particular, include the release date as
   ```python
   BuildingsPy Changelog
   ---------------------

   Version 1.1.0, July 26, 2012 -- Release 1.1
   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   - Added ...
   ```
1. In ```doc/source/conf.py```, update the version numbers on the lines
   ```bash
   # The short X.Y version.
   version = "1.1"
   # The full version, including alpha/beta/rc tags.
   release = "1.1.1"
   ```
1. In ```doc/source/install.rst```, update the version numbers.
1. Set environment variables and delete temporary files by running from ```BuildingsPy``` the commands
   ```bash
   export PYTHONPATH=${PYTHONPATH}:`pwd`
   find . \( -name '*~' -or -name '.DS_Store' \) -delete
   ```
1. Run
   ```bash
   make dist
   ```
1. To copy the files to the server, run
   ```bash
   postBuildingsPyToWeb.sh
   ```


