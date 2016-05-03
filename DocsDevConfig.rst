.. _plugin_config:




Plugin Configuration
====================


You can get and set configuration options using Pootle's config app.

Using this system, configuration can be set at 3 levels

- System-wide
- Per-model
- Per-object

Keys do not have to be unique and are a maximum of 255 chars.

Values are stored as JSON strings, so can be any JSON-serializable value.


Retrieving a configuration object
---------------------------------


.. code-block:: python

   >>> from pootle.core.delegate import config
   >>> config.get()
   []

.. code-block:: python

   >>> from pootle_project.models import Project
   >>> config.get(Project)
   []

.. code-block:: python

   >>> project = Project.objects.first()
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

   >>> config.get().set_config("foo", "global bar")
   >>> config.get(Project).get_config("foo")
   u'global bar'


.. code-block:: python

   >>> config.get(Project).set_config("foo", "model bar")
   >>> config.get(Project).get_config("foo")
   u'model bar'


.. code-block:: python

   >>> config.get(Project, instance=project).set_config("foo", "instance bar")
   >>> config.get(Project, instance=project).get_config("foo")
   u'instance bar'


.. code-block:: python

   >>> config.get(Project, instance=project).set_config("foo", "bar2")
   >>> config.get(Project, instance=project).get_config("foo")
   u'bar2'



Appending configuration
-----------------------

.. code-block:: python

   >>> config.get().append_config("appended_foo", "appending1")
   >>> config.get().append_config("appended_foo", "appending1")
   >>> config.get().append_config("appended_foo", "appending2")
   >>> config.get().append_config("appended_foo", "appending3")


Getting configuration
---------------------

.. code-block:: python

   >>> config.get(Project).get_config("foo")
   u'global bar'
   >>> config.get(Project).get_config("foo")
   u'model bar'
   >>> config.get(Project, instance=project).get_config("foo")
   u'instance bar'

.. code-block:: python

   >>> config.get(Project).get_config("appended_foo")
   Traceback (most recent call last):
   ...
   MultipleObjectsReturned: get() returned more than one Config -- it returned 4!



Listing configuration
---------------------


