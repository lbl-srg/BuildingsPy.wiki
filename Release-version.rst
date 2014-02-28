To update the ``BuildingsPy`` python package, proceed as follows:

#. In ``BuildingsPy/setup.py``, update the version number in the section

   .. code-block:: python

      setup(
      name = "buildingspy",
      version = "1.1.0",

#. Update the file ``BuildingsPy/CHANGES.txt``, in particular, include
   the release date as

   .. code-block:: rst
   
      BuildingsPy Changelog
      ---------------------

      Version 1.1.0, July 26, 2012 -- Release 1.1
      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
      - Added ...

#. In ``doc/source/conf.py``, update the version numbers on the lines

   .. code-block:: bash

      # The short X.Y version. 
      version = "1.1" 
      # The full version, including alpha/beta/rc tags. 
      release = "1.1.1"

#. Set environment variables and delete temporary files by running from
   ``BuildingsPy`` the commands

   .. code-block:: bash

      export PYTHONPATH=``pwd`` 
      find . ( -name '\*~' -or -name '.DS\_Store' ) -delete 

#. Run

   .. code-block:: bash

       make dist
       postBuildingsPyToWeb.sh
       python setup.py sdist register

#. Upload the ``.egg``, ``.zip`` and ``.tar.gz`` from ``dist`` to
   https://pypi.python.org/pypi/buildingspy

#. Update http://simulationresearch.lbl.gov/modelica/Download

#. Tag the version in git using

   .. code-block:: bash

      git tag -a v1.4.0 -m "Tagged version 1.4.0"
      git push origin --tags
