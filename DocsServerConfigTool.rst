.. _config_tool:


Pootle config tool
==================



Global configuration
--------------------

.. code-block:: bash

   $ pootle config
   No configuration found


.. code-block:: bash

   $ pootle config -s foo bar
   $ pootle config
   Pootle                    foo                       bar


.. code-block:: bash

   $ pootle config -s foo bar2
   $ pootle config
   Pootle                    foo                       bar2


.. code-block:: bash

   $ pootle config -g foo
   bar2


Model configuration
-------------------

.. code-block:: bash

   $ pootle config pootle_project.project
   No configuration found


.. code-block:: bash

   $ pootle config pootle_project.project -s foo bar
   $ pootle config
   pootle_project.project    foo                       bar


.. code-block:: bash

   $ pootle config pootle_project.project -s foo bar2
   $ pootle config
   pootle_project.project    foo                       bar2


.. code-block:: bash

   $ pootle config pootle_project.project -g foo
   bar2


Object configuration
--------------------

.. code-block:: bash

   $ pootle config pootle_project.project 1
   No configuration found


.. code-block:: bash

   $ pootle config pootle_project.project 1 -s foo bar
   $ pootle config pootle_project.project 1
   pootle_project.project[1] foo                       bar


.. code-block:: bash

   $ pootle config pootle_project.project 1 -s foo bar2
   $ pootle config pootle_project.project 1
   pootle_project.project[1] foo                       bar2


.. code-block:: bash

   $ pootle config pootle_project.project 1 -g foo
   bar2



Object configuration using non-pk field
---------------------------------------

.. code-block:: bash

   $ pootle config pootle_project.project tutorial -o code
   No configuration found


.. code-block:: bash

   $ pootle config pootle_project.project tutorial -o code -s foo bar
   $ pootle config pootle_project.project tutorial -o code
   pootle_project.project[tutorial]  foo                       bar
   $ pootle config pootle_project.project tutorial -o code -s foo bar2
   $ pootle config pootle_project.project tutorial -o code
   pootle_project.project[tutorial]  foo                       bar2
   $ pootle config pootle_project.project tutorial -o code -g foo
   bar2


Appending configurations
------------------------



Listing configurations
----------------------


Clearing configurations
-----------------------



Getting and setting JSON data
-----------------------------
