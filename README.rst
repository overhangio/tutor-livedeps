Real time python package installation for Open edX
==================================================

This is a plugin for `Tutor <https://docs.tutor.edly.io>`_ that provides real time python package installation for Open edX platforms. This means you do not need to rebuild the openedx image whenever you add a new package. This is achieved by storing these packages in Django storage and downloading them inside each LMS/CMS container.

Installation
------------

This plugin stores the built packages in a private object storage bucket, so it depends on a plugin that provides one. It uses `tutor-objectstorage <https://github.com/overhangio/tutor-objectstorage>`_ (RustFS by default; Azure and external S3 are also supported), the successor to the archived tutor-minio. Install and enable it first — it is not yet published on PyPI, so install it from Git:

``pip install git+https://github.com/overhangio/tutor-objectstorage.git@release``

``tutor plugins enable objectstorage``

.. note::

   ``tutor-objectstorage`` cannot be enabled at the same time as ``tutor-minio`` — both configure Open edX's default object storage. If you are migrating from tutor-minio, disable it first with ``tutor plugins disable minio``.

Then install and enable livedeps:

``tutor plugins install livedeps``

``tutor plugins enable livedeps``

Then create the private ``livedeps`` bucket and build the openedx image:

``tutor local do init --limit=objectstorage``

``tutor images build openedx``

The packages are stored in a dedicated, private bucket (``OBJSTORAGE_LIVEDEPS_BUCKET_NAME``, ``livedeps`` by default) that tutor-objectstorage creates when this plugin is enabled. With the ``external_s3`` backend, create that bucket yourself and keep it private.

Upgrading from a version that stored packages in the public bucket
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Earlier versions stored the package archive in the public ``OBJSTORAGE_BUCKET_NAME`` bucket. After upgrading both plugins, run::

    tutor config save
    tutor local do init --limit=objectstorage
    tutor images build openedx
    tutor local start -d
    tutor local do livedeps

In order: these create the private bucket, rebuild the openedx image so it contains the new ``livedeps`` script, restart the platform on that image, and finally move the archive into the private bucket and delete the old public copy. The image must be rebuilt first: ``do livedeps`` runs the script from the image, and the old script would upload the archive to the public bucket again. Until the last command runs, the old archive keeps being used, so installed packages keep working.


Configuration
-------------

``LIVEDEPS`` (default: ``"[]"``)

To add a new package to this config run 

``tutor config save --append LIVEDEPS=package_name``

To remove an old package from this config run 

``tutor config save --remove LIVEDEPS=package_name``

Then run the following command to install the packages that are present in the ``LIVEDEPS`` config (make sure tutor is already running before executing this command):

``tutor local/k8s do livedeps``

You must wait 1 minute after running this command to see the changes reflected in the LMS/CMS.


Troubleshooting
---------------

This Tutor plugin is maintained by Rahat Ali from `Edly <https://edly.io>`__. Community support is available from the official `Open edX forum <https://discuss.openedx.org>`__. Do you need help with this plugin? See the `troubleshooting <https://docs.tutor.edly.io/troubleshooting.html>`__ section from the Tutor documentation.

License
-------

This work is licensed under the terms of the `GNU Affero General Public License (AGPL) <https://github.com/overhangio/tutor-livedeps/blob/release/LICENSE.txt>`_.