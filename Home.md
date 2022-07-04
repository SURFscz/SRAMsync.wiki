## Purpose of SRAMsync

[SRAM](https://sbs.sram.surf.nl/)sync is an LDAP synchronization script written in Python. Originally it was developed for synchronization between SRAM and an LDAP at SURF, such that different SURF Research services would be able to obtain user attributes and grant users access to the services. The first versions were tailored towards the specific needs of SURF, version 2 takes things a little further and generalizes a few pieces a bit more such that its applicability is extended.

## Installation

The SRAMsync package can be installed by pip. Use the following to install
the latest from the *main* branch on GitHub:

```bash
pip install git+https://github.com/SURFscz/SRAMsync.git#egg=SRAMsync
```

If you wish to use a specific version you should use the following:

```bash
pip install git+https://github.com/SURFscz/SRAMsync.git@v3.0.0#egg=SRAMsync
```

The exact versions, i.e. the  *@v3.0.0* in the above url, can be found the
[tags page](https://github.com/venekamp/SRAMsync/tags) at GitHub.

## Invocation

The SRAMsync package contains an executable called: `sync-with-sram`. It takes
a single argument and options. This argument is either a YAML configuration
file that tells where to find the LDAP to sync from, baseDN, bindDN and
password, or it is a path to a directory containing at least one configuration
file. The configuration file also tells what groups need to be synced and what
they will be called in the destination LDAP.

## Structure of sync-with-sram

The `sync-with-sram` consists of a main loop that iterates over the SRAM
LDAP as defined per configuration. The main loop does not do anything more than
this iteration. For example, it does not write entries into a destination LDAP.
In fact, the main loop in unaware what it should do with all encountered
entries. All it does is emitting events when some action should be required.
Events are triggered when for example the main loop detects that a new user is
added to SRAM. Now it is up to whoever is responsible for dealing with such an
event and what it really means. In case of a new user this should ultimately
end with a user being added to some destination LDAP, but it is not the
responsibility of the main loop. Instead the configuration requires an
`EventHandler` class to be instantiated that takes care of this functionality.

A design choice was to dynamically load derived `EventHandler` classes. Thereby
allowing for multiple implementations of emitted events. This allows for
flexibility such that `sync-with-sram` can be invoked for any number of
environments which need to synchronize SRAM LDAP attributes. Although,
`sync-with-sram` started out as an LDAP to LDAP synchronization process, given
its design the destination end does not need to be an LDAP. It is up to an
`EventHandler` class to decide what needs to be done.