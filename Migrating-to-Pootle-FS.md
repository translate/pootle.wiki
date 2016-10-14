While Pootle will continue to support `update_stores` and `sync_stores` this will eventually be deprecated.  Thus it makes sense to migrate your stores to Pootle FS.

These steps will convert a project currently hosted in `POOTLE_TRANSLATION_DIRECTORY` into a Pootle FS localfs project.


Preperation
-----------

1. (optional) Disable the project to prevent translators working on the files. You can also, quite safely, perform the migration live.
2. `sync_stores` to ensure that all translations in Pootle are on the filesystem.  The filesystem and Pootle should now have exactly the same data.

   .. code:: console

      (env) pootle sync_stores --project=MYPROJECT


Setup Pootle FS
---------------

1. In the Project Admin interface, change the *Project Tree Stype* to 'Allow pootle_fs to manage filesystems'

   Image

2. Under 'Filesystems' set  the following:

   * *Filesystem backend* localfs
   * *Backend URL or path* the value of POOTLE_TRANSLATION_DIRECTORY + MYPROJECT, e.g. /path/to/pootle/transaltions/MYPROJECT


First synchronization
---------------------

Now that our project is setup we can initiate the first synchronization to ensure all files are tracked:

.. code:: console

   (env) pootle fs add --force MYPROJECT
   (env) pootle fs sync MYPROJECT


This will use translations from Pootle and ignore those on the filesystem.


Variations on the theme
-----------------------

The process above outlines how you can move an `update_stores` project to Pootle FS on the local filesystem with Pootle winning.  You might want to do some other things such as:

Filesystem wins
^^^^^^^^^^^^^^^

The `sync_stores` in our first recipe ensures that everything is in sync.  However if you have scripts that commit and update files you might prefer to let the filesystem win in which case rather use:

.. code:: console

   (env) pootle fs fetch --force MYPROJECT


Migrating to version control
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Make sure you've installed the needed Pootle FS for the version control backend you are using.
2. (optional but recommended) Disable the project.
3. Ensure you have synchronized all your files and committed them to your version control system.
3. Instead of ``localfs``, set the backend appropriately.
4. Set the URL to your version control repository.
5. Synchronise as follows:

   .. code:: console
   (env) pootle fs fetch --force MYPROJECT
   (env) pootle fs sync MYPROJECT

