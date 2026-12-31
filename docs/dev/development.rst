#################
Development guide
#################

This page provides procedures and guidelines for developing and contributing to Squarebot.

Scope of contributions
======================

Squarebot is an open source package, meaning that you can contribute to Squarebot itself, or fork Squarebot for your own purposes.

Since Squarebot is intended for internal use by Rubin Observatory, community contributions can only be accepted if they align with Rubin Observatory's aims.
For that reason, it's a good idea to propose changes with a new `GitHub issue`_ before investing time in making a pull request.

Squarebot is developed by the Rubin Observatory SQuaRE team.

.. _GitHub issue: https://github.com/lsst-sqre/squarebot/issues/new

.. _dev-environment:

Setting up a local development environment
==========================================

Local development requires:

- Python 3.14
- Uv_
- Docker or a compatible container runtime (used by the test suite to run Kafka via testcontainers_)

First, clone the Squarebot repository:

.. code-block:: sh

   git clone https://github.com/lsst-sqre/squarebot.git
   cd squarebot

Squarebot is a uv_ workspace with two packages: the ``squarebot`` server application at the repository root and the published ``rubin-squarebot`` client in :file:`client`.
Set up the development environment, which installs both packages and all dependency groups from the committed :file:`uv.lock` and installs the pre-commit hooks:

.. code-block:: sh

   make init

``make init`` runs ``uv sync --frozen --all-groups`` to create the :file:`.venv` virtual environment and ``prek install`` to set up the Git hooks.
Activate the environment in any shell where you want the ``nox``, ``mypy``, and other tools on your path:

.. code-block:: sh

   source .venv/bin/activate

.. _pre-commit-hooks:

Pre-commit hooks
================

The pre-commit hooks ensure that files are valid and properly formatted.
prek runs the hooks that are listed in :file:`.pre-commit-config.yaml`.
The hooks are automatically installed by running :command:`make init`.

When these hooks fail, your Git commit will be aborted.
To proceed, stage the new modifications and proceed with your Git commit.

Refer to the :file:`.pre-commit-config.yaml` file for the list of hooks that are run.
You can run the hooks over the whole tree at any time with:

.. tab-set::

   .. tab-item:: In venv
      :sync: venv

      .. code-block:: sh

         nox -s lint

   .. tab-item:: Without pre-installation
      :sync: uv

      .. code-block:: sh

         uv run --only-group=nox nox -s lint

.. _dev-run-tests:

Running tests
=============

To test all components of Squarebot, run nox_, which tests the library the same way that the GitHub Actions CI workflow does.
The ``test`` session stands up a Kafka broker with testcontainers_, so Docker must be running, but you do **not** need to start a broker yourself.

.. tab-set::

   .. tab-item:: In venv
      :sync: venv

      .. code-block:: sh

         nox

   .. tab-item:: Without pre-installation
      :sync: uv

      .. code-block:: sh

         uv run --only-group=nox nox

File linting, type checking, and unit tests are run as separate nox sessions:

.. tab-set::

   .. tab-item:: In venv
      :sync: venv

      .. code-block:: sh

         nox -s lint
         nox -s typing
         nox -s test

   .. tab-item:: Without pre-installation
      :sync: uv

      .. code-block:: sh

         uv run --only-group=nox nox -s lint
         uv run --only-group=nox nox -s typing
         uv run --only-group=nox nox -s test

With the ``test`` session, you can run a specific test file or directory by passing pytest arguments after ``--``:

.. tab-set::

   .. tab-item:: In venv
      :sync: venv

      .. code-block:: sh

         nox -s test -- tests/handlers/post_message_test.py

   .. tab-item:: Without pre-installation
      :sync: uv

      .. code-block:: sh

         uv run --only-group=nox nox -s test -- tests/handlers/post_message_test.py

The ``rubin-squarebot`` client has its own test sessions, including compatibility runs against its supported Python versions and a lowest-direct dependency resolution:

.. tab-set::

   .. tab-item:: In venv
      :sync: venv

      .. code-block:: sh

         nox -s client_test
         nox -s client_test_compat
         nox -s client_test_oldest

   .. tab-item:: Without pre-installation
      :sync: uv

      .. code-block:: sh

         uv run --only-group=nox nox -s client_test
         uv run --only-group=nox nox -s client_test_compat
         uv run --only-group=nox nox -s client_test_oldest

To see a listing of specific nox sessions, run:

.. tab-set::

   .. tab-item:: In venv
      :sync: venv

      .. code-block:: sh

         nox --list

   .. tab-item:: Without pre-installation
      :sync: uv

      .. code-block:: sh

         uv run --only-group=nox nox --list

.. _dev-packaging:

Building the client package
===========================

The ``rubin-squarebot`` client is the package that is published to PyPI.
To build its sdist and wheel and check them, run the ``packaging`` session:

.. tab-set::

   .. tab-item:: In venv
      :sync: venv

      .. code-block:: sh

         nox -s packaging

   .. tab-item:: Without pre-installation
      :sync: uv

      .. code-block:: sh

         uv run --only-group=nox nox -s packaging

The session runs the same build and checks as the :guilabel:`Test PyPI package build` job of the GitHub Actions CI workflow, which builds the package that a release uploads to PyPI:

- It builds the sdist and wheel into :file:`dist` with ``uv build``, which accepts only the build tools that are pinned with hashes in :file:`uv.lock`.
- It checks the wheel with ``check-wheel-contents`` and checks the metadata and README of the sdist and wheel with ``twine check --strict``.

The files in the wheel are dated by the last commit rather than by the time of the build, so building the same commit again with the same build tools gives an identical wheel.
The sdist differs from one build to the next.

The tools come from two dependency groups:

- The ``build`` group in :file:`client/pyproject.toml` repeats the ``requires`` list of the ``[build-system]`` table in the same file, so that :file:`uv.lock` pins the build tools (setuptools, setuptools_scm, and wheel) and their dependencies.
  Keep the two lists the same.
  If you change ``build-system.requires``, make the same change in the ``build`` group and run ``uv lock``.
  The build fails if it needs a package that the ``build`` group doesn't pin.
- The ``packaging`` group in the root :file:`pyproject.toml` provides ``check-wheel-contents`` and ``twine``.

Both groups are pinned in :file:`uv.lock`, so their versions change only when the locked dependencies are updated (see :ref:`dev-update-deps`).

.. _dev-update-deps:

Updating dependencies
=====================

Pinned dependencies live in the root :file:`uv.lock`, and the hooks are pinned in :file:`.pre-commit-config.yaml`.
To upgrade the locked dependencies and the hooks, run:

.. code-block:: sh

   make update-deps

To upgrade the dependencies and re-sync your local environment in one step, run ``make update`` (which runs ``make update-deps`` followed by ``make init``).

``make update-deps`` updates every pin in :file:`uv.lock`, including the build tools and package checks used to build the client package (see :ref:`dev-packaging`), and every hook.
It takes the newest release that is at least seven days old.
The packages that Rubin Observatory publishes are exempt from this wait, so the command takes their newest release.
They are listed in the ``UV_COOLDOWN_EXEMPT`` variable in the :file:`Makefile`: documenteer, safir, and safir-logging.
To exempt another package for good, add its name to that variable.
To exempt a package for a short time, see :ref:`dev-update-deps-exemption`.

The GitHub Actions workflows install the uv release that :file:`uv.lock` pins, so they use a new uv release as soon as :file:`uv.lock` changes.
The command also sets the uv image in the :file:`Dockerfile` to that release (:file:`scripts/update-uv-version.sh`).
Nothing else changes the image, so the image build uses a new uv release only after a pull request made with ``make update-deps``.
A new release of a build tool is used to build a release only after it has gone through a pull request that updates :file:`uv.lock`.

.. _dev-update-deps-exemption:

When the wait blocks a release you need
---------------------------------------

``make update-deps`` can't take a release that is less than seven days old unless the package is exempt.
You see that in two ways:

- A :file:`pyproject.toml` requires such a release, because you or a Dependabot security update raised a requirement.
  ``make update-deps`` stops with "No solution found", and the Periodic CI workflow, which runs ``make update-deps`` before its tests, fails, until the release is seven days old.
- :file:`uv.lock` holds such a release and no :file:`pyproject.toml` requires it, for example after a Dependabot security update of a package that only the lock names.
  ``make update-deps`` moves the package back to an older release.
  To take the newer release again once, run ``uv lock --upgrade-package <name>`` after ``make update-deps``.

To keep the release, exempt the package for now and pin it, in one commit:

#. In the :file:`Makefile`, below the ``UV_COOLDOWN_EXEMPT`` list:

   .. code-block:: make

      # Temporary: example-package 1.2.3 (released 2027-01-05).
      # Remove with its constraint in pyproject.toml after 2027-01-12:
      # https://github.com/lsst-sqre/squarebot/issues/<number>
      UV_COOLDOWN_EXEMPT += example-package

#. In the root :file:`pyproject.toml`, add a ``[tool.uv]`` table.
   The repository is a uv workspace, and uv reads the constraints of the workspace root only, so the pin doesn't go in :file:`client/pyproject.toml`.

   .. code-block:: toml

      [tool.uv]
      # Temporary: see UV_COOLDOWN_EXEMPT in the Makefile.
      constraint-dependencies = ["example-package==1.2.3"]

   The pin is needed.
   An exempt package gets its newest release with no wait, so without the pin a later ``make update-deps`` could take a release that is newer than the one you checked.

#. Open an issue to remove both, and link it in the :file:`Makefile` comment.

Then run ``make update-deps`` again (or ``uv lock``, to change nothing else), which records the constraint in :file:`uv.lock`, and include :file:`uv.lock` in the commit.

When the release is seven days old, delete the ``+=`` line, the constraint and their comments, and run ``make update-deps``.

Hook pins
---------

Each hook repository in :file:`.pre-commit-config.yaml` is pinned to a commit, and a comment names the tag of that commit:

.. code-block:: yaml

   rev: 3e8a8703264a2f4a69428a0aa4dcb512790b2c8c  # frozen: v6.0.0

``make update-deps`` runs ``prek autoupdate --freeze --cooldown-days 7``, which moves each hook to its newest tag that is at least seven days old and updates the commit and the comment together.
Don't run ``prek autoupdate`` without ``--freeze``, because it replaces the commits with tags.
The command also passes the tag patterns in the ``PREK_EXCLUDE_TAGS`` variable of the :file:`Makefile` as ``--exclude-tag`` options, so that a hook doesn't move to a pre-release tag such as ``v4.0.0-alpha.8`` or ``10.0.0b4``.
Without those options, ``prek autoupdate`` takes a pre-release when it is the newest tag.
The pin protects against a tag that is moved in the hook repository.
A pinned hook still installs its tool from PyPI.

Dependabot
----------

Dependabot opens a grouped pull request each month for each of:

- the GitHub Actions;
- the Docker base image;
- the dependencies that :file:`pyproject.toml` names, which it updates together with :file:`uv.lock` (the ``uv`` updates);
- the hooks in :file:`.pre-commit-config.yaml`, where it updates the commit and the comment of each pin together (the ``pre-commit`` updates).

Each of these updates waits seven days before it takes a release, like ``make update-deps``.
Dependabot security updates don't wait.

Dependabot doesn't update these:

- A package that is only in :file:`uv.lock`, and not named in :file:`pyproject.toml`.
  It changes with ``make update-deps`` or with a Dependabot security update, which doesn't wait seven days.
- The uv image in the :file:`Dockerfile`.
  A Dependabot pull request can raise the ``uv`` pin in :file:`uv.lock`, which the workflows then install, or the version of the ``uv-lock`` hook, past the uv release in the image.
  Nothing compares these versions, and the next ``make update-deps`` brings them to the same release.

Building documentation
======================

Documentation is built with Sphinx_:

.. tab-set::

   .. tab-item:: In venv
      :sync: venv

      .. code-block:: sh

         nox -s docs

   .. tab-item:: Without pre-installation
      :sync: uv

      .. code-block:: sh

         uv run --only-group=nox nox -s docs

The built documentation is located in the :file:`docs/_build/html` directory.
The ``docs`` session also regenerates the OpenAPI schema by importing the application, so the session sets dummy ``KAFKA_BOOTSTRAP_SERVERS`` and Slack secrets; no running broker is required.

To check the documentation for broken links, run:

.. tab-set::

   .. tab-item:: In venv
      :sync: venv

      .. code-block:: sh

         nox -s docs-linkcheck

   .. tab-item:: Without pre-installation
      :sync: uv

      .. code-block:: sh

         uv run --only-group=nox nox -s docs-linkcheck

.. _dev-change-log:

Updating the change log
=======================

Squarebot uses scriv_ to maintain its change log.

When preparing a pull request, run

.. tab-set::

   .. tab-item:: In venv
      :sync: venv

      .. code-block:: sh

         nox -s scriv-create

   .. tab-item:: Without pre-installation
      :sync: uv

      .. code-block:: sh

         uv run --only-group=nox nox -s scriv-create

This will create a change log fragment in :file:`changelog.d`.
Edit that fragment, removing the sections that do not apply and adding entries for your pull request.

Change log entries use the following sections:

- **Backward-incompatible changes**
- **New features**
- **Bug fixes**
- **Other changes** (for minor, patch-level changes that are not bug fixes, such as logging formatting changes or updates to the documentation)

Do not include a change log entry solely for updating pinned dependencies, without any visible change to Squarebot's behavior.
Every release is implicitly assumed to update all pinned dependencies.

These entries will eventually be cut and pasted into the release description for the next release, so the Markdown for the change descriptions must be compatible with GitHub's Markdown conventions for the release description.
Specifically:

- Each bullet point should be entirely on one line, even if it contains multiple sentences.
  This is an exception to the normal documentation convention of a newline after each sentence.
  Unfortunately, GitHub interprets those newlines as hard line breaks, so they would result in an ugly release description.
- Avoid using too much complex markup, such as nested bullet lists, since the formatting in the GitHub release description may not be what you expect and manually editing it is tedious.

.. _style-guide:

Style guide
===========

Code
----

- The code style follows :pep:`8`, though in practice lean on Ruff_ to format the code for you. Use :sqr:`072` for architectural guidance. Use :sqr:`075` for the client-server monorepo architecture and :sqr:`076` for the Pydantic-based Avro schemas.

- Use :pep:`484` type annotations.
  The ``nox -s typing`` test session, which runs mypy_, ensures that the project's types are consistent.

- Write tests for Pytest_.

Documentation
-------------

- Follow the `LSST DM User Documentation Style Guide`_, which is primarily based on the `Google Developer Style Guide`_.

- Document the Python API with numpydoc-formatted docstrings.
  See the `LSST DM Docstring Style Guide`_.

- Follow the `LSST DM ReStructuredTextStyle Guide`_.
  In particular, ensure that prose is written **one-sentence-per-line** for better Git diffs.

.. _`LSST DM User Documentation Style Guide`: https://developer.lsst.io/user-docs/index.html
.. _`Google Developer Style Guide`: https://developers.google.com/style/
.. _`LSST DM Docstring Style Guide`: https://developer.lsst.io/python/style.html
.. _`LSST DM ReStructuredTextStyle Guide`: https://developer.lsst.io/restructuredtext/style.html
