## Installation

The SRAMsync package can be installed by pip. Use the following to install the latest from the main branch on GitHub:

`pip install git+https://github.com/SURFscz/SRAMsync.git#egg=SRAMsync`

If you wish to use a specific version you should use the following:

`pip install git+https://github.com/SURFscz/SRAMsync.git@v3.0.0#egg=SRAMsync`

The exact versions, i.e. the @v3.0.0 in the above url, can be found the [tags page](https://github.com/venekamp/SRAMsync/tags) at GitHub.

## Invocation

The SRAMsync package contains an executable called: sync-with-sram. It takes a single argument and options. This argument is either a YAML configuration file that tells where to find the LDAP to sync from, baseDN, bindDN and password, or it is a path to a directory containing at least one configuration file. The configuration file also tells what groups need to be synced and what they will be called in the destination LDAP.