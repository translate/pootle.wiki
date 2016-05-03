.. _plugin_config:




Plugin Configuration
====================


You can get and set configuration options using Pootle's
config app.

Using this system, configuration can be set at 3 levels

- System-wide
- Per-model
- Per-object


Retrieving a configuration object
---------------------------------


.. code-block:: python

   >>> from pootle.core.delegate import config
   >>> 
   >>> config.get()
   []

.. code-block:: python

   >>> from pootle_project.models import Project
   >>> 
   >>> config.get(Project)
   []

.. code-block:: python

   >>> project = Project.objects.first()
   >>> 
   >>> config.get(Project, instance=project)
   []

.. code-block:: python
  
   >>> type(config.get())
   <class 'pootle_config.managers.ConfigQuerySet'>

.. code-block:: python

   >>> config.get().filter(key="foo")
   []


Setting configuration
---------------------

.. code-block:: python

   >>> config.get().set_config("foo", "bar")


.. code-block:: python

   >>> config.get(Project).set_config("foo", "bar")


.. code-block:: python

   >>> config.get(Project, instance=project).set_config("foo", "bar")




Appending configuration
-----------------------


Getting configuration
---------------------



Listing configuration
---------------------


