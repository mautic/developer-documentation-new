How to install Mautic with DDEV
###############################

.. note:: 
    If you get stuck, join the lively Mautic Community on :xref:`Mautic Slack` or the :xref:`Developer Forum` for support and answers. **Please first post in the forum**, then share the link in Slack, so others can learn from your question.

Pre-requisites with DDEV
========================
1. You should have DDEV and Docker or Colima installed on your machine. If not, please follow the instructions here: :xref:`ddev install`

Installing Mautic is a two-step process:
========================================
1. Clone this repository

.. code-block:: bash

    git clone https://github.com/mautic/mautic.git

.. Note:: Clone the repository in the directory where you want to install Mautic.

1. Install Mautic running DDEV.

.. vale off

.. code-block:: bash

    cd mautic
    ddev start

.. vale on

.. list-table:: Users and passwords
    :header-rows: 1

    * - Username
      - Password
    * - ``admin``
      - ``Maut1cR0cks!``
    * - ``sales``
      - ``Maut1cR0cks!``

.. Note:: Versions of Mautic prior to 5.1 use the password ``mautic``

When DDEV finishes and you log in with the credentials listed in the preceding table, Mautic opens on the Dashboard. A fresh install has no data yet, so the default widgets show 'No data found'. Once you see this Dashboard, your development environment is up and running.

.. image:: images/default_dashboard.png
    :alt: Default Mautic Dashboard after a successful install, with widgets showing 'No data found'

Test SAML login
===============

To test a change to SAML login, run Mautic against a local SAML identity provider in DDEV. The identity provider uses the same SimpleSAMLphp image as Mautic's CI. It's an optional DDEV service, so ``ddev start`` downloads and starts it only while SAML login is on.

To turn on SAML login, run:

.. code-block:: bash

    ddev saml on

The command starts the identity provider and adds its SAML settings to ``config/local.php``. Open Mautic in a private browser window. Mautic redirects you to the identity provider, where you log in as one of these test Users:

.. list-table:: SAML test Users
    :header-rows: 1

    * - Username
      - Password
      - What it tests
    * - ``user1``, ``user2``
      - ``password``
      - A new User. Mautic creates the User with the Administrator Role on the first login.
    * - ``admin``
      - ``password``
      - The existing Mautic administrator.

To change the test Users or their attributes, edit ``.ddev/saml/authsources.php``.

If Mautic already uses another SAML identity provider, ``ddev saml on`` stops and changes nothing. To use the local identity provider, first remove the other one in **Configuration > User/Authentication Settings**.

To turn off SAML login, run:

.. code-block:: bash

    ddev saml off

The command removes the SAML settings from ``config/local.php`` and stops the identity provider. You then log in with a Mautic username and password again.
