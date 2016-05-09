#doctest: +ELLIPSIS
.. _translation_file_finder:


Translation File Finder
=======================


For a given translation path with scan a filesystem looking for matching files.

Translation paths are given in the format

.. code-block::

   /path/to/my/translation/resources/<directory_path>/<lang>/<filename>


Paths are matched using a regex, and the `directory_path`, `lang` and `filename`
matches can be read from the results.


Retrieving a Translation file finder
------------------------------------

The finder should be given an absolute file path.

.. code-block:: python

   >>> from pootle_fs.finder import TranslationFileFinder
   >>> finder = TranslationFileFinder("/path/to/<lang>.po")
   >>> finder
   <pootle_fs.finder.TranslationFileFinder object at ...>


Matching a simple filepath
--------------------------

This will match a file and interpret the filename without the ext as the language, if the file matches.

If the `<filename>` tag is not used filename and language are both set with the parsed path.

.. code-block:: python

   >>> finder.match_filepath("/path/to/foo.po")
   ('/path/to/foo.po', {'lang': 'foo', 'ext': 'po', 'filename': 'foo', 'directory_path': ''})

   >>> finder.match_filepath("/path/to/some-foo.po") 
   ('/path/to/some-foo.po', {'lang': 'some-foo', 'ext': 'po', 'filename': 'some-foo', 'directory_path': ''})
   
   >>> finder.match_filepath("/path/to/another_foo.po")
   ('/path/to/another_foo.po', {'lang': 'another_foo', 'ext': 'po', 'filename': 'another_foo', 'directory_path': ''})


The translation path does not include any subdirectories, so this does not match

.. code-block:: python

   >>> finder.match_filepath("/path/to/bar/foo.po") is None
   True


Matching a filepath with filename
---------------------------------

With the following examples, the matcher will look for a section to use in Pootle as the filename

.. code-block:: python

   >>> finder = TranslationFileFinder("/path/to/<lang>/<filename>.po")

This will not match, because it must match both the lang and filename.

.. code-block:: python

   >>> finder.match_filepath("/path/to/foo.po") is None
   True

But this will match both filename and lang.

.. code-block:: python

   >>> finder.match_filepath("/path/to/foo/bar.po")
   ('/path/to/foo/bar.po', {'lang': 'foo', 'ext': 'po', 'directory_path': '', 'filename': 'bar'})


Translation paths can be structured according to requirements

.. code-block:: python

   >>> finder = TranslationFileFinder("/path/to/<lang>/some/other/<filename>.po")

   >>> finder.match_filepath("/path/to/foo/bar.po") is None
   True

   >>> finder.match_filepath("/path/to/foo/some/other/bar.po")
   ('/path/to/foo/some/other/bar.po', {'lang': 'foo', 'ext': 'po', 'directory_path': '', 'filename': 'bar'})


The elements can appear in any order, and anywhere in the translation path.

.. code-block:: python

   >>> finder = TranslationFileFinder("/path/to/<filename>/some/<lang>/other.po")

   >>> finder.match_filepath("/path/to/foo/some/other/bar.po") is None
   True

   >>> finder.match_filepath("/path/to/foo/some/bar/other.po")
   ('/path/to/foo/some/bar/other.po', {'lang': 'bar', 'ext': 'po', 'directory_path': '', 'filename': 'foo'})




