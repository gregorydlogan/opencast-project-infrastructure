User Setup
==========

These scripts deal with the initial set-up of user accounts for servers part of
Opencast's project infrastructure.

First, install the required Ansible roles and collections:

    ansible-galaxy install -r requirements.yml

To deploy/update the settings run:

    ansible-playbook deploy-users.yml [--limit host-or-group]
