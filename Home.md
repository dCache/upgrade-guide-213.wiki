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
<h4 id="adminshellgotmajorfacelift">Admin shell got major face lift</h4>

<p>The admin shell has been reworked entirely. We have taken several
design cues from the PostgreSQL shell,l <code>psql</code>, that most dCache admins
are familiar with.</p>

<p>Most notably, the command set is syntactically divided into built-in
commands affecting the shell itself and commands sent to connected
dCache cells. The former are all prefixed with a backslash while the
latter are not. This syntactic separation means that the shell
commands are available at any time, even when connected to a
cell. E.g. the <code>cd</code> command got replaced by <code>\c</code>, allowing one to
connect to a different cell without first having to disconnect from the
current cell. Thus there is no need for a <code>..</code> command.</p>

<p>The shell provides built-in help for the shell commands using
<code>\?</code>. This help is separate from the regular help output of the
connected cell. The latter is available using the new <code>\h</code> command
(the classic <code>help</code> command still works, but will not provide color
highlighting).</p>

<p>All built-in shell commands provide full tab completion, including for
the arguments. E.g. <code>\c</code> provides tab completion on the cell name; it
will complete on all well-known cells, all local cells of the domain
of the connected cell, and on domain names of fully qualified
addresses.</p>

<p>The new <code>\l</code> command lists cells. By default it lists well known cells
and cells of the domain of the connected cell. Wildcards for fully
qualified addresses however match all cells, e.g. <code>\l p*@*</code> lists all
cells starting with the letter <em>p</em> (<code>\l p*@</code> is a shorthand for the
same); and <code>\l *@fooBar</code> lists all cells of domain <code>fooBar</code> (with the
shorthand <code>\l @fooBar</code>).</p>

<p>As part of the face lift, both the shell prompt and the welcome message
got updated. The prompt is partially configurable using the new
<code>admin.prompt</code> property.</p>

<p>The old shell provided several utility commands at the “root”
level. These commands are no longer supported, but most of them can be
mimicked using some of the new commands introduced.</p>

<p>We provide a brief summary of the new commands in the tables below, as
well as a comparison of the old and new commands.</p>

<table align="center" class="table table-condensed table-striped small">
 <caption>Cell address wildcards</caption>
 <thead>
 <tr>
<th>Pattern</th>
<th>Meaning</th>
</tr>
 </thead>
 <tbody>
 <tr>
 <td>cell@domain</td>
 <td>Fully qualified cell address.</td>
 </tr>
 <tr>
 <td>cell</td>
 <td>Well known cell.</td>
 </tr>
 <tr>
 <td>GLOB@domain</td>
 <td>All cells matching GLOB in domain.</td>
 </tr>
 <tr>
 <td>cell@GLOB</td>
 <td>All cells called cell in any domain matching GLOB.</td>
 </tr>
 <tr>
 <td>cell@</td>
 <td>Short for cell@*, i.e. any cell called cell in any domain.</td>
 </tr>
 <tr>
 <td>@domain</td>
 <td>Short for *@domain, i.e. any cell in the domain called domain. </td>
 </tr>
 <tr>
 <td>@</td>
 <td>Short for *@*, i.e. any cell in the entire system.</td>
 </tr>
 <tr>
 <td>*@domain1:cell@domain2</td>
 <td>Source routed cell path. The asterix is not a wildcard!</td>
 </tr>
 </tbody>
</table>

<table align="center" class="table table-condensed table-striped small">
 <caption>Admin shell commands illustrated</caption>
 <thead>
 <tr>
<th>Command</th>
<th>Meaning</th>
</tr>
 </thead>
 <tbody>
 <tr>
 <td><code>\?</code></td>
 <td>Show a summary of shell commands.</td>
 </tr>
 <tr>
 <td>
<code>\?</code> CMD</td>
 <td>Show help of shell command CMD.</td>
 </tr>
 <tr>
 <td><code>\h</code></td>
 <td>Show a summary of commands of connected cell.</td>
 </tr>
 <tr>
 <td>
<code>\h</code> CMD</td>
 <td>Show help of command CMD of connected cell.</td>
 </tr>
 <tr>
 <td>
<code>\c</code> CELL</td>
 <td>Connect to well-known cell.</td>
 </tr>
 <tr>
 <td>
<code>\c</code> CELL@DOMAIN</td>
 <td>Connect to fully qualified cell.</td>
 </tr>
 <tr>
 <td>
<code>\c</code> CELL USER</td>
 <td>Connect to cell as user.</td>
 </tr>
 <tr>
 <td><code>\l</code></td>
 <td>List all well-known cells and cells local to the currently connected domain.</td>
 </tr>
 <tr>
 <td>
<code>\l</code> GLOB</td>
 <td>List all cells matching the cell wildcard.</td>
 </tr>
 <tr>
 <td><code>\q</code></td>
 <td>Quit shell.</td>
 </tr>
 <tr>
 <td>
<code>\s</code> CELL CMD</td>
 <td>Send CMD to cell.</td>
 </tr>
 <tr>
 <td>
<code>\s</code> CELL1,CELL2 CMD</td>
 <td>Send CMD to cell1 and cell2.</td>
 </tr>
 <tr>
 <td>
<code>\s</code> GLOB CMD</td>
 <td>Send CMD to all cells matching the cell wildcard.</td>
 </tr>
 <tr>
 <td>
<code>\sn</code> CMD</td>
 <td>Send CMD to pnfs manager (name space).</td>
 </tr>
 <tr>
 <td>
<code>\sp</code> CMD</td>
 <td>Send CMD to pool manager.</td>
 </tr>
 <tr>
 <td>
<code>\sl</code> PATH CMD</td>
 <td>Send CMD to all pools containing the file described by PATH.</td>
 </tr>
 <tr>
 <td>
<code>\sl</code> PNFSID CMD</td>
 <td>Send CMD to all pools containing the file described by PATH.</td>
 </tr>
 </tbody>
</table>
<table align="center" class="table table-condensed table-striped small">
 <caption>Keyboard shortcuts</caption>
 <thead>
 <tr>
<th>Key</th>
<th>Meaning</th>
</tr>
 </thead>
 <tbody>
 <tr>
 <td>^C</td>
 <td>Interrupt currently running command.</td>
 </tr>
 <tr>
 <td>^D</td>
 <td>Quit shell.</td>
 </tr>
 <tr>
 <td>^R</td>
 <td>Search history.</td>
 </tr>
 <tr>
 <td>TAB</td>
 <td>Complete command or argument.</td>
 </tr>
 </tbody>
</table>

<table align="center" class="table table-condensed table-striped small">
 <caption>Tricks</caption>
 <thead>
 <tr>
 <th>Command</th>
 <th>What it does</th>
 </tr>
 </thead>
 <tbody>
 <tr>
 <td><code>\s System@ kill System</code></td>
 <td>Restart all domains.</td>
 </tr>
 <tr>
 <td><code>\sl /path/to/file rep ls $1</code></td>
 <td>List all replicas of the file.</td>
 </tr>
 <tr>
 <td><code>\sl /path/to/file rep rm $1</code></td>
 <td>Remove all removable replicas of the file.</td>
 </tr>
 <tr>
 <td><code>\sl /path/to/file rep set sticky -o=me -l=60000 $1</code></td>
 <td>Add a 60s sticky bit owner by me to all replicas of the file.</td>
 </tr>
 <tr>
 <td><code>\sn cacheinfoof /path/to/file</code></td>
 <td>Get cache locations of the file.</td>
 </tr>
 <tr>
 <td><code>\sn cacheinfoof /path/to/file</code></td>
 <td>Get cache locations of the file.</td>
 </tr>
 </tbody>
</table>

<table align="center" class="table table-condensed table-striped small">
 <caption>Replacements for legacy commands</caption>
 <thead>
 <tr>
<th>Old</th>
<th>New</th>
<th>Remark</th>
</tr>
 </thead>
 <tbody>
 <tr>
 <td>
<code>flags ls</code> <em>file</em>
</td>
 <td>
<code>\sn flags ls</code> <em>file</em>
</td>
 <td>Output format is different.</td>
 </tr>
 <tr>
 <td>
<code>flags remove</code> <em>file</em> <em>key</em>
</td>
 <td>
<code>\sn flags remove</code> <em>file</em> -<em>key</em>
</td>
 <td></td>
 </tr>
 <tr>
 <td>
<code>flags set</code> <em>file</em> <em>key</em> <em>value</em>
</td>
 <td>
<code>\sn flags set</code> <em>file</em> -<em>key</em>=<em>value</em>
</td>
 <td></td>
 </tr>
 <tr>
 <td><code>getpoolbylink</code></td>
 <td></td>
 <td></td>
 </tr>
 <tr>
 <td>
<code>modify poolmode enable</code> <em>pool</em>[,<em>pool</em>…]</td>
 <td>
<code>\s</code> <em>pool</em>,[<em>pool</em>…] <code>pool enable</code>
</td>
 <td></td>
 </tr>
 <tr>
 <td>
<code>modify poolmode disable</code> <em>pool</em>[,<em>pool</em>…][<em>code</em> [<em>message</em>]] [<em>options</em>]</td>
 <td>
<code>\s</code> <em>pool</em>,[<em>pool</em>…] <code>pool disable</code> [<em>code</em> [<em>message</em>]][<em>options</em>]</td>
 <td></td>
 </tr>
 <tr>
 <td>
<code>p2p</code> <em>pnfsid</em> <em>source</em> <em>target</em>
</td>
 <td>
<code>\s</code> <em>source</em> <code>migration cache -pnfsid=</code><em>pnfsid</em> <em>target</em>
</td>
 <td></td>
 </tr>
 <tr>
 <td>
<code>p2p</code> <em>pnfsid</em>
</td>
 <td>
<code>\sp replicate</code> <em>pnfsid</em> localhost</td>
 <td>The new form is non-blocking.</td>
 </tr>
 <tr>
 <td>
<code>pnfs map</code> <em>path</em>
</td>
 <td>
<code>\sn pnfsidof</code> <em>path</em>
</td>
 <td></td>
 </tr>
 <tr>
 <td><code>quota query</code></td>
 <td></td>
 <td></td>
 </tr>
 <tr>
 <td>
<code>repinfoof</code> <em>file</em>
</td>
 <td>
<code>\sl</code> <em>file</em> <code>rep ls $1</code>
</td>
 <td>Output format is different.</td>
 </tr>
 <tr>
 <td>
<code>set deletable</code> <em>pnfsid</em>
</td>
 <td>
<code>\sn flags set</code> <em>pnfsid</em> <code>-d=true</code><br>
 <code>\sl</code> <em>pnfsid</em> <code>ret set cached $1</code>
</td>
 <td>Note that neither form touches the sticky bit.</td>
 </tr>
 <tr>
 <td>
<code>set sticky</code> <em>file</em>
</td>
 <td>
<code>\sl</code> <em>file</em> <code>rep set sticky $1 on</code>
</td>
 <td></td>
 </tr>
 <tr>
 <td>
<code>set sticky</code> <em>pnfsid</em> <code>-target=</code><em>pool</em>
</td>
 <td>
<code>\s</code> <em>pool</em> <code>rep set sticky</code> <em>pnfsid</em> on</td>
 <td>No equivalent command when using path.</td>
 </tr>
 <tr>
 <td>
<code>set unsticky</code> <em>file</em>
</td>
 <td>
<code>\sl</code> <em>file</em> <code>rep set sticky $1 off</code>
</td>
 <td></td>
 </tr>
 <tr>
 <td>
<code>set unsticky</code> <em>pnfsid</em> <code>-target=</code><em>pool</em>
</td>
 <td>
<code>\s</code> <em>pool</em> <code>rep set sticky</code> <em>pnfsid</em> off</td>
 <td>No equivalent command when using path.</td>
 </tr>
 <tr>
 <td>
<code>uncache</code> <em>file</em>
</td>
 <td>
<code>\sl</code> <em>file</em> <code>rep rm -force $1</code>
</td>
 <td></td>
 </tr>
 <tr>
 <td>
<code>uncache</code> <em>pnfsid</em> <code>-target=</code><em>pool</em>
</td>
 <td>
<code>\s</code> <em>pool</em> <code>rep rm -force</code> <em>pnfsid</em>
</td>
 <td>No equivalent command when using path.</td>
 </tr>
 </tbody>
</table>