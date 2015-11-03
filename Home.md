Welcome to the upgrade-guide-213 wiki!
# About this document
The dCache golden release upgrade guides aim to make migrating between golden releases easier by compiling all important information into a single document. The document is based on the release notes of versions 2.7, 2.8, 2.9 and 2.10. In contrast to the release notes, the guide ignores minor changes and is structured more along the lines of functionality groups rather than individual services.

Although the guide aims to collect all information required to upgrade from dCache 2.10 to 2.13, there is information in the release notes not found in this guide. The reader is advised to at least have a brief look at the release notes found at dCache.org.

There are plenty of changes to configuration properties, default values, log output, admin shell commands, admin shell output, etc. If you have scripts that generate dCache configuration, issue shell commands, or parse the output of shell commands or log files, then you should expect that these scripts need to be adjusted. This document does not list all those changes.
# About this release
dCache 2.10 is the sixth golden (long term support) release of dCache. The release will be supported at least until summer 2017. This is the recommended release for the second LHC run.

As always, the amount of changes between this and the previous golden release is staggering. We have tried to make the upgrade process as smooth as possible, while at the same time moving the product forward. This means that we try to make dCache backwards compatible with the previous golden release, but not at the expense of changes that we believe improve dCache in the long run.

The most visible change when upgrading is that most configuration properties have been renamed, and some have changed default values. Many services have been renamed, split, or merged. These changes require work when upgrading, even though most of them are cosmetic - they improve the consistency of dCache and thus ease the configuration, but those changes do not fundamentally affect how dCache works.

`dCache pools from version 2.10 can be mixed with services from dCache 2.13. This enables a staged roll-out in which non-pool nodes are upgraded to 2.13 first, followed by pools later. It is however recommended to upgrade to the latest version of 2.10 before performing a staged roll-out.`

`Upgrading directly from versions prior to 2.10 is not officially supported. If you run versions before 2.10, we recommend upgrading to 2.10 first. That is not to say that upgrading directly to 2.10 is not possible, but we have not explicitly tested nor documented such an upgrade path. [-> NEEDS check]`

Downgrading after upgrade is not possible without manual intervention: In particular database schemas have to be rolled back before downgrade. If pools use the Berkeley DB meta data back-end, these need to be converted to the file back-end before downgrading and then back to the Berkeley DB back-end after downgrade.
# Relevant changes & Incompatibilities
* **Java 8** is *required* for running dCache 2.13. Both the **Oracle JDK** and **OpenJDK** are *supported*.
* The **broadcast** service has been dropped and needs to be removed from the layout file.
* The **dir** service has been dropped and needs to be removed from the layout file.
* The **loginbroker** service has been dropped and needs to be removed from the layout file.
* The **dcache import** commands have been removed.
* The **admin shell** has been *reimplemented* and the user interface has changed.
* Support for **JMS brokers** (ActiveMQ and OpenMQ) *has been removed*.
* Support for **Terracotta load balancing** *has been removed*.
* The **httpd** service reads certificates from */etc/grid-security* and no longer uses **Java Key Store files**.
* **pnfsmanager** and **cleaner** services need to be configured according to the presence of a replica or spacemanager service.
* dCache now defaults to expect a **spacemanager** service. If not present, several services need to be configured not to expect a **spacemanager**.
* The default cell name of the **spacemanager** service was changed from **SrmSpaceManager** to **SpaceManager**.
* The **default database names** and owners for all services have *changed*.
* The pool **Berkeley DB** meta data format has *changed*. No change is required upon upgrading, but downgrading is not possible without explicitly converting the format.

# Services
## Merged and split services
## Removed services
### Login broker service replaced by publish-subscribe messaging
The loginbroker service is no longer supported. This service acted as a directory service for doors and was used by srm, info, and httpd to find doors. The functionality has been replaced by publish-subscribe messaging.

To control which doors are used by srm, httpd and the info provider, a new tag system has been introduced. Doors may be tagged by setting the *.loginbroker.tags property, and the consuming services may in turn filter doors by those tags. E.g. will only use doors that has one of the tags defined by srm.protocols.tags.

By default, the srm service only uses doors tagged as srm and the info-provider only publishes doors tagged as glue. By default, all doors are tagged as both srm and glue.

As part of this change, both the publishing and consuming services have been extended with several new lb commands. Doors can dynamically change the tags they publish, as well as stop publishing read or write capabilities (thus preventing SRM from using those doors). Similarly, consuming services like srm have been extended with commands to list collected information about doors:
>     lb disable [-read] [-write]  # suspend publishing capabilities
>     lb enable [-read] [-write]  # resume publishing capabilities
>     lb ls [-l] [-protocol=<string>]<...>  # list collected login broker information
>     lb set tags <tags><...>  # set published tags
>     lb set threshold <load>  # set threshold load for OOB updates
>     lb set update <seconds>  # set login broker update frequency
>     lb update # refresh login broker information

### DCAP directory service is auto instantiated
The dir service used by DCAP to provide directory listing has been removed. The corresponding cell is now automatically instantiated whenever a DCAP door is created. Upon upgrade, the dir service must be removed from the layout file.

## Renamed services and properties:

# Configuration
## Naming conventions
* **nfs.properties:** nfs.service.loginbroker.* variables have been replaced by nfs.loginbroker.*.

# Layout files
# Databases
* The **chimera schema** is *updated* upon upgrade.
## New defaults for database names and owners
* The defaults for database names are now such that each logical database is stored separately. Except for Chimera, this means that each RDBMS enabled service uses its own database. The default name is that of the service, e.g. srm stores its data in a database called srm, and the spacemanager service stored its data in a database called spacemanager.
* The default owner has been changed to dcache for all databases, including Chimera.
* New common configuration properties control the defaults for all databases, but per service overrides are of course possible:

>     #  ---- Default host of RDBMS used by various services.
>     #
>     #   Various services need an RDBMS. Each service is recommended to use its
>     #   own logical database, but these may or may not be hosted in the same RDBMS
>     #   instance. This setting defines the host of the RDBMS used.
>     #
>     dcache.db.host = localhost
>     
>     #  ---- Default RDBMS user account by various services.
>     #
>     dcache.db.user = dcache
>     
>     #  ---- Default password of RDBMS used by various services.
>     #
>     dcache.db.password =
>     
>     #  ---- Default password file for RDBMS used by various services.
>     #
>     #   Follows the format of the PostgreSQL pgpass file format. Avoids putting
>     #   the passwords in the dCache configuration files.
>     #
>     dcache.db.password.file =

* Upon upgrade, existing sites should update the settings to match the previous setup:

>     srm.db.name = dcache
>     srm.db.user = srmdcache
>     
>     spacemanager.db.name = dcache
>     spacemanager.db.user = srmdcache
>     
>     pinmanager.db.name = dcache
>     pinmanager.db.user = srmdcache
>     
>     transfermanagers.db.name = dcachet
>     transfermanagers.db.user = srmdcache
>     
>     replica.db.name = replicas
>     replica.db.user = srmdcache
>     
>     chimera.db.name = chimerac
>     chimera.db.user = chimera
>     
>     billing.db.name = billing
>     billing.db.user = srmdcache
>     
>     alarms.db.name = alarms
>     alarms.db.user = srmdcache

## Layout files

