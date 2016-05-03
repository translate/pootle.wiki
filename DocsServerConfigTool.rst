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
   Pootle                    foo                       bar


.. code-block:: bash

   $ pootle config pootle_project.project -s foo bar2
   $ pootle config
   Pootle                    foo                       bar2


.. code-block:: bash

   $ pootle config pootle_project.project -g foo
   bar2




