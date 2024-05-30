na_oracle_deploy_nfs
=========

This is a simplified version of Oracle database deployment for NetApp ONTAP storage either on-prem or cloud with NFS protocol via Ansible automation. It covers following tasks. 

    Linux kernel configuration for Oracle.
    Oracle database installation and configuration for Linux.

For detailed instructions, please refer to specific solutions document.

License
-------

By accessing, downloading, installing or using the content in this repository, you agree the terms of the License laid out in [License](license.txt) file.

Note that there are certain restrictions around producing and/or sharing any derivative works with the content in this repository. Please make sure you read the terms of the [License](license.txt) before using the content. If you do not agree to all of the terms, do not access, download or use the content in this repository.

Requirements
------------

    Ansible version: 2.10 and above
    Python 3
    Python libraries:
    netapp-lib
    xmltodict
    jmespath

    ONTAP Cluster: 9.3-9.13

    Oracle Linux 7/8.2
    RHEL 7/8


Tags Info
---------


Author Information
------------------

allen.cao@netapp.com
NetApp Solutions Engineering
