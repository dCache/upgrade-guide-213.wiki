The ultimate golden release upgrade guide
How to get from dCache 2.10 to dCache 2.13
Authors
Gerd Behrmann <behrmann@ndgf.org>
Paul Millar <paul.millar@desy.de>
Revised edition by: 
Marc Caubet <mcaubet@pic.es>
About this Document
The dCache golden release upgrade guides aim to make migrating between golden releases easier by compiling all important information into a single document. The document is based on the release notes of versions 2.7, 2.8, 2.9 and 2.10. In contrast to the release notes, the guide ignores minor changes and is structured more along the lines of functionality groups rather than individual services.
Although the guide aims to collect all information required to upgrade from dCache 2.10 to 2.13, there is information in the release notes not found in this guide. The reader is advised to at least have a brief look at the release notes found at dCache.org.
There are plenty of changes to configuration properties, default values, log output, admin shell commands, admin shell output, etc. If you have scripts that generate dCache configuration, issue shell commands, or parse the output of shell commands or log files, then you should expect that these scripts need to be adjusted. This document does not list all those changes.
About this Release
dCache 2.13 is the sixth golden (long term support) release of dCache. The release will be supported at least until summer 2017. This is the recommended release for the second LHC run.
As always, the amount of changes between this and the previous golden release is staggering. We have tried to make the upgrade process as smooth as possible, while at the same time moving the product forward. This means that we try to make dCache backwards compatible with the previous golden release, but not at the expense of changes that we believe improve dCache in the long run.
The most visible change when upgrading is that most configuration properties have been renamed, and some have changed default values. Many services have been renamed, split, or merged. These changes require work when upgrading, even though most of them are cosmetic - they improve the consistency of dCache and thus ease the configuration, but those changes do not fundamentally affect how dCache works.
dCache pools from version 2.10 can be mixed with services from dCache 2.13. This enables a staged roll-out in which non-pool nodes are upgraded to 2.13 first, followed by pools later. It is however recommended to upgrade to the latest version of 2.10 before performing a staged roll-out. [→ NEEDS TO BE REVISED]
Upgrading directly from versions prior to 2.10 is not officially supported. If you run versions before 2.10, we recommend upgrading to 2.10 first. That is not to say that upgrading directly to 2.13 is not possible, but we have not explicitly tested nor documented such an upgrade path.
Downgrading after upgrade is not possible without manual intervention: In particular database schemas have to be rolled back before downgrade. If pools use the Berkeley DB meta data back-end, these need to be converted to the file back-end before downgrading and then back to the Berkeley DB back-end after downgrade.
Executive summary
Highlights from dCache release 2.13:
major overhaul of admin interface,
robust internal delete and flush notification,
info-provider generates timestamps on published objects,
pool migration module maintains last-access-time,
pool implements strict LRU garbage collection,
improved shutdown in space-manager,
reserving space from a linkgroup may be authorised by GID,
better scalability in FTP doors,
new admin commands for nfs service,
recording of FTS-specific information,
xrootd doors support the protocol's asynchronous open.
support for custom HTTP response headers
Incompatibilities
Java 8 is required for running dCache 2.13. Both the Oracle JDK and OpenJDK are supported.
The chimera schema is updated upon upgrade.
The admin shell has been reimplemented and the user interface has changed.
The broadcast service has been dropped and needs to be removed from the layout file.
The dir service has been dropped and needs to be removed from the layout file.
The loginbroker service has been dropped and needs to be removed from the layout file.
Support for JMS brokers (ActiveMQ and OpenMQ) has been removed.
Support for Terracotta load balancing has been removed.
The httpd service reads certificates from /etc/grid-security and no longer uses Java Key Store files.
The dcache import commands have been removed.
pnfsmanager and cleaner services need to be configured according to the presence of a replica or spacemanager service.
dCache now defaults to expect a spacemanager service. If not present, several services need to be configured not to expect a spacemanager.
The default cell name of the spacemanager service was changed from SrmSpaceManager to SpaceManager.
The default database names and owners for all services have changed.
The pool Berkeley DB meta data format has changed. No change is required upon upgrading, but downgrading is not possible without explicitly converting the format.
Services
This section describes renamed, collapsed, split, and removed services. A summary of the changes is contained in the following table.

Service
Configuration / Remark
admin
New admin interface. Add '-s legacy' to use old method.
broadcast
Service removed
loginbroker
Service removed
dir
Service removed
httpd
JGlobus for TLS. Support for multiple httpd instances.
pnfsmanager

spacemanager
Default dcache.enable.space-reservation=true 
srmspacemanager
It has been renamed to “spacemanager”

Removed Services
BroadCast Service
Broadcast service replaced by publish-subscribe messaging
The broadcast service is no longer supported and must be removed from the layout file on upgrade.
The functionality of the broadcast service have been replaced by an integrated multicast ability in the cell messaging system. Sending cells publish messages on a common topic while receiving cells subscribe to these topics. The topic is a regular cell address and is analogous to a multicast group in networking. This cell address is not bound to any particular cell. Instead the new TOPIC route directs messages published to a topic to all subscribers.
The system is transparent and does not require any configuration.
LoginBroker service
LoginBroker service replaced by publish-subscribe messaging
The loginbroker service is no longer supported. This service acted as a directory service for doors and was used by srm, info, and httpd to find doors. The functionality has been replaced by publish-subscribe messaging.
To control which doors are used by srm, httpd and the info provider, a new tag system has been introduced. Doors may be tagged by setting the *.loginbroker.tags property, and the consuming services may in turn filter doors by those tags. E.g. will only use doors that has one of the tags defined by srm.protocols.tags.
By default, the srm service only uses doors tagged as srm and the info-provider only publishes doors tagged as glue. By default, all doors are tagged as both srm and glue.
As part of this change, both the publishing and consuming services have been extended with several new lb commands. Doors can dynamically change the tags they publish, as well as stop publishing read or write capabilities (thus preventing SRM from using those doors). Similarly, consuming services like srm have been extended with commands to list collected information about doors:
lb disable [-read] [-write]  # suspend publishing capabilities
lb enable [-read] [-write]  # resume publishing capabilities
lb ls [-l] [-protocol=<string>]<...>  # list collected login broker information
lb set tags <tags><...>  # set published tags
lb set threshold <load>  # set threshold load for OOB updates
lb set update <seconds>  # set login broker update frequency
lb update # refresh login broker information
Dir service
dir service removed → DCAP directory service is auto instantiated
The dir service used by DCAP to provide directory listing has been removed. The corresponding cell is now automatically instantiated whenever a DCAP door is created. Upon upgrade, the dir service must be removed from the layout file.
Other removed services
Support for JMS removed
Several years ago, an alternative messaging system based on the Java Messaging Services specification was introduced in dCache. This allowed external message brokers like ActiveMQ and OpenMQ to be used with dCache. This feature never caught on and we have removed all support for JMS.
Support for Terracotta removed
The srm service has supported a load-balancing system called Terracotta. This system supported running multiple SRM instances in a load-balancing setup. To our knowledge, this system has never been utilized by any site, and our internal evaluation showed that the overhead was relatively large. To avoid wasting developer resources on an unused feature, all support for Terracotta has been removed
'dcache import' command removed
Since certificates no longer need to be imported into Java Keystore files, the dcache import commands have been removed from the dcache script.
What's new
Admin service
Admin shell got major face lift
The admin shell has been reworked entirely. We have taken several design cues from the PostgreSQL shell,l psql, that most dCache admins are familiar with.
Most notably, the command set is syntactically divided into built-in commands affecting the shell itself and commands sent to connected dCache cells. The former are all prefixed with a backslash while the latter are not. This syntactic separation means that the shell commands are available at any time, even when connected to a cell. E.g. the cd command got replaced by \c, allowing one to connect to a different cell without first having to disconnect from the current cell. Thus there is no need for a .. command.
The shell provides built-in help for the shell commands using \?. This help is separate from the regular help output of the connected cell. The latter is available using the new \h command (the classic help command still works, but will not provide color highlighting).
All built-in shell commands provide full tab completion, including for the arguments. E.g. \c provides tab completion on the cell name; it will complete on all well-known cells, all local cells of the domain of the connected cell, and on domain names of fully qualified addresses.
The new \l command lists cells. By default it lists well known cells and cells of the domain of the connected cell. Wildcards for fully qualified addresses however match all cells, e.g. \l p*@* lists all cells starting with the letter p (\l p*@ is a shorthand for the same); and \l *@fooBar lists all cells of domain fooBar (with the shorthand \l @fooBar).
As part of the face lift, both the shell prompt and the welcome message got updated. The prompt is partially configurable using the new admin.prompt property.
The old shell provided several utility commands at the "root" level. These commands are no longer supported, but most of them can be mimicked using some of the new commands introduced.
We provide a brief summary of the new commands in the tables below, as well as a comparison of the old and new commands.

Cell address wildcards
Pattern
Meaning
cell@domain
Fully qualified cell address.
cell
Well known cell.
GLOB@domain
All cells matching GLOB in domain.
cell@GLOB
All cells called cell in any domain matching GLOB.
cell@
Short for cell@*, i.e. any cell called cell in any domain.
@domain
Short for *@domain, i.e. any cell in the domain called domain. 
@
Short for *@*, i.e. any cell in the entire system.
*@domain1:cell@domain2
Source routed cell path. The asterix is not a wildcard!

Admin shell commands illustrated
Command
Meaning
\?
Show a summary of shell commands.
\? CMD
Show help of shell command CMD.
\h
Show a summary of commands of connected cell.
\h CMD
Show help of command CMD of connected cell.
\c CELL
Connect to well-known cell.
\c CELL@DOMAIN
Connect to fully qualified cell.
\c CELL USER
Connect to cell as user.
\l
List all well-known cells and cells local to the currently connected domain.
\l GLOB
List all cells matching the cell wildcard.
\q
Quit shell.
\s CELL CMD
Send CMD to cell.
\s CELL1,CELL2 CMD
Send CMD to cell1 and cell2.
\s GLOB CMD
Send CMD to all cells matching the cell wildcard.
\sn CMD
Send CMD to pnfs manager (name space).
\sp CMD
Send CMD to pool manager.
\sl PATH CMD
Send CMD to all pools containing the file described by PATH.
\sl PNFSID CMD
Send CMD to all pools containing the file described by PATH.

Keyboard shortcuts
Key
Meaning
^C
Interrupt currently running command.
^D
Quit shell.
^R
Search history.
TAB
Complete command or argument.

Tricks
Command
What it does
\s System@ kill System
Restart all domains.
\sl /path/to/file rep ls $1
List all replicas of the file.
\sl /path/to/file rep rm $1
Remove all removable replicas of the file.
\sl /path/to/file rep set sticky -o=me -l=60000 $1
Add a 60s sticky bit owner by me to all replicas of the file.
\sn cacheinfoof /path/to/file
Get cache locations of the file.
\sn cacheinfoof /path/to/file
Get cache locations of the file.

Replacements for legacy commands
Old
New
Remark
flags ls file 
\sn flags ls file 
Output format is different.
flags remove file key 
\sn flags remove file -key 

flags set file key value 
\sn flags set file -key=value 

getpoolbylink


modify poolmode enable pool[,pool…]
\s pool,[pool…] pool enable 

modify poolmode disable pool[,pool…][code [message]] [options]
\s pool,[pool…] pool disable [code [message]][options]

p2p pnfsid source target 
\s source migration cache -pnfsid=pnfsid target 

p2p pnfsid 
\sp replicate pnfsid localhost
The new form is non-blocking.
pnfs map path 
\sn pnfsidof path 

quota query


repinfoof file 
\sl file rep ls $1 
Output format is different.
set deletable pnfsid 
\sn flags set pnfsid -d=true
\sl pnfsid ret set cached $1 
Note that neither form touches the sticky bit.
set sticky file 
\sl file rep set sticky $1 on 

set sticky pnfsid -target=pool 
\s pool rep set sticky pnfsid on
No equivalent command when using path.
set unsticky file 
\sl file rep set sticky $1 off 

set unsticky pnfsid -target=pool 
\s pool rep set sticky pnfsid off
No equivalent command when using path.
uncache file 
\sl file rep rm -force $1 

uncache pnfsid -target=pool 
\s pool rep rm -force pnfsid 
No equivalent command when using path.

Admin shell provides better scripting support
The new admin shell detects whether it is connected to a pseudo terminal. If it isn't, it typically means the input and output are redirected such as when connecting from a script. In this case the admin shell disables all styling: No welcome message, no prompt, no echo, no color highlighting, no command history. This makes it much easier to script the admin shell.
Admin shell automatically creates history file
Admin shell has had support for persistent command history for a long time. This feature was however only enabled if one manually created the file used to store the command history. This file is now created automatically if it doesn't exist.
New legacy subsystem provides compatibility with old scripts
To support old scripts, the old shell is available as the legacy ssh subsystem. One can connect to this subsystem by adding the -s legacy option to the ssh command line.
We do however recommend that scripts are updated to use the new shell.
Admin no longer hard-codes cell addresses
Several new properties allow communication details to be configured:
admin.service.poolmanager=${dcache.service.poolmanager}
admin.service.poolmanager.timeout=30000
(one-of?MILLISECONDS|SECONDS|MINUTES|HOURS|DAYS)admin.service.poolmanager.timeout.unit=MILLISECONDS

admin.service.spacemanager=${dcache.service.spacemanager}
admin.service.spacemanager.timeout=30000
(one-of?MILLISECONDS|SECONDS|MINUTES|HOURS|DAYS)admin.service.spacemanager.timeout.unit=MILLISECONDS

admin.service.pnfsmanager=${dcache.service.pnfsmanager}
admin.service.pnfsmanager.timeout=30000
(one-of?MILLISECONDS|SECONDS|MINUTES|HOURS|DAYS)admin.service.pnfsmanager.timeout.unit=MILLISECONDS

admin.service.acm=${dcache.service.acm}
admin.service.acm.timeout=30000
(one-of?MILLISECONDS|SECONDS|MINUTES|HOURS|DAYS)admin.service.acm.timeout.unit=MILLISECONDS
Many admin shell commands now accept hex and octal values
Many admins shell commands now accept hexadecimal and octal numeric arguments. Hexdecimal arguments must be prefixed by 0x and octal arguments by 0.
Improved pcells compatibility
Several changes have been made to simplify maintaining compatibility with the pcells GUI. As part of these changes, the admin service now redirects pcells requests to the appropriate dCache cell, allowing pcells to be used even if pnfsmanager, poolmanager or spacemanager use non-default names.
Improved cell message communication
The internal cell communication has been heavily restructured. Most of these changes are internal and - except for maybe minor latency improvements - are invisible to the user. There are however also several bug fixes to corner cases, as well as improvements in logging and routing failure handling. One may observe more routing errors being logged; such errors happened in previous versions too, but were not always logged.
Several changes to the message routing logic were made. These changes mostly affect non-default topologies, enabling use cases not possible in previous versions. When matured, these use cases will be documented separately.
Route maintenance logic has been updated. The most immediately observable changes are the new output format of the route command in the System cell, the fact that route deletion requires the full route to be specified, and that duplicate routes are allowed (messages are routed through the first route that matches).
Admin ping command provides RTT
The ping command in the System cell is now blocking and measures the round trip time.
WebDAV changes
Support for multiple httpd instances
With the improved pcells decoupling from dCache, it is now possible to have several httpd services in the same dCache instance. One needs to give each a unique name, but that's the only configuration tweak needed.
httpd uses JGlobus for certificate handling
When hosting the webadmin service, httpd supports HTTP over TLS. dCache now uses JGlobus for TLS, or more specifically, for the certificate handling required for TLS. The immediate consequence is that one no longer has to import host and CA certificates into a Java Keystore file. The httpd service can now read those directly from your /etc/grid-security directory.
Robust delete notification for spacemanager, replica, and pinmanager
The spacemanager, replica, and pinmanager services rely on receiving notifications for when files are deleted. Previously, these were sent by both pnfsmanger and cleaner, but both used unreliable notifications. This in particular affected spacemanager: If the spacemanager was shut down while pnfsmanager or cleaner were running, the services could quickly get out of sync, resulting in leaked files in spacemanager.
This notification has now been replaced by a robust notification from cleaner. The deleted file is not removed from the trash table until the receiving services have been notified and have confirmed the notification. Whether the notification is send is controlled by the new cleaner.enable.space-reservation and cleaner.enable.replica settings. These settings must be in sync with whether space management or replica management is used in this dCache instance.
It is assumed that every dCache instance has a pinmanager. If you don't have one, the easiest solution is to add this service upon upgrade.
SpaceManager changes
Robust flush notification for spacemanager
Similar to the delete notification, the unreliable flush notification previously sent by pools was replaced by a reliable notification from pnfsmanager. The new pnfsmanager.enable.space-reservation controls whether these notifications are sent. One consequence is that if spacemanager is down, flush to tape will halt.
dCache expects spacemanager by default
The defaults have changed such that it is assumed that space reservations are supported unless explicitly disabled. In other words, the property dcache.enable.space-reservation now defaults to true.
This change has been made because it is a safer default. In a system without space management, forgetting to set the above property to false simply results in a non-functioning system. In a system with space management, forgetting to set this property to true results in lost notifications, causing silent database inconsistencies. Thus true is the safer default.
Sites without space manager will have to set dcache.enable.space-reservation to false on all doors and other head nodes.
As before, one has to have a spacemanager instance in the layout file to support space reservations. The change in defaults is merely whether the rest of dCache expects space manager to be running or not.
Space manager has been renamed
The default space manager name has been changed to SpaceManager. In previous versions, the default was SrmSpaceManager, but since the space manager service is independent of the SRM service, this name was misleading. For compatibility, a temporary alias was added to allow the admin service to use both names.
Space manager supports less intrusive link group update command
The space manager update link groups command no longer blocks the space manager while the link groups are updated. The command returns once the updated information is being used.
Improved shutdown logic in space manager
If space manager discards requests during shutdown, the requesting service is now notified about the discarded messages. This allows for faster recovery after a space manager service restart.
Link group authorization by GID
The link group authorization file now supports authorization by GID. This allows space manager to be use with anonymous protocols like plain DCAP, plain xrootd and plain NFS.
Space manager provides better select failures
Space manager now provides better error messages when unable to find a suitable link group of write pool. It also provides better error code to distinguish permission and configuration errors from other errors. Doors like DCAP, NFS and FTP make use of these error codes to decide whether to retry requests or which error codes to send to clients.
InfoProvider changes
Info provider supports configurable service names
The names of the pinmanager and poolmanager services used by the info provider are now configurable.
Info provider generates timestamp attributes
Info provider now adds a GLUE2EntityCreationTime attribute to all the GLUE 2 entities it creates.
PinManager changes
Pinmanager provides better error messages
Pin manager now distinguishes between several different causes for failing to pin a file.
PoolManager & Pool changes
Pool migration module maintains last access time
The new -atime option to the migration commands allow migrated files to keep the original access time. This allows the garbage collection order to be maintained.
Pool garbage collector implements strict LRU
Previous versions of the sweeper implemented an approximation of least-recently-used (LRU). Starting with version 2.13 it implements real LRU.
New pool safe-guards in case of repository errors
Additional safe guards to automatically disable a pool in case of fatal errors have been added. A pool will now also stop flushing files to tape if it has been marked dead.
Better HTTP error handling in pools
Previous versions would disconnect the client on every error. Starting with version 2.13, the pool will try to keep the connection alive.
Pool Berkeley DB meta data format change
The Berkeley DB library used by pools for meta data has been upgraded. The update is forward compatible in that the new version can read the old meta data. However once upgraded, the pool cannot be downgraded to previous versions. If a downgrade is required, the meta data needs to first be converted to the file backend before the downgrade, and then back to the db backend after the downgrade.
Asynchronous pool selection
Pool selection requests in doors may now be asynchronous, meaning the door does not need to maintain a thread for the duration of pool selection. This is currently only utilized by the FTP door.
Pool HSM commands provide helpful error messages
Thanks to Onno Zweers from SARA for contributing a patch that allows the hsm set and hsm unset commands to provide more helpful error messages.
Chimera / NameSpace changes
Chimera cleans old leaked tag inodes upon upgrade
A bug in Chimera caused tag inodes to be leaked upong directory deletion. The bug was fixed in 2.10, however to reduce the impact of the fix, already leaked inodes were not deleted. When upgrading to 2.13, such inodes are automatically removed. Depending on the number of tag inodes, this procedure may take a while (from minutes to hours).
As always, if an nfs service has been placed ahead of the pnfsmanager service in a domain, the database schema update has to be triggered manually by running dcache database update before starting dCache.
Chimera relaxes permission checks on stat
In compliance with POSIX, Chimera no longer requires execute permissions for the containing directory to stat a file.
Name space services provides timing gauges for Chimera calls
The info command of the pnfsmanager service has been extended to provide timing information for Chimera calls.
Door changes
Unified mover timeout handling in doors
Doors have several timeouts related to starting a mover on a pool, however the precise semantics were not unified. With this version, all doors use common timeout concepts for pool selection, mover creation and mover queuing.
Timing gauges support asynchronous processing
The srm provides gauges for measuring the executing time of various request. Some of these requests are asynchronous and as a result appeared to be much faster than they really are. The gauges have now been extended to support asynchronous processing and the measured time now reflects the true processing time of such request.
New admin commands for NFS service
Previous versions showed information about all transfers, pools and clients as part of its info output. This tended to clutter the output and also caused a lot of unnecessary information to be collected by the info service.
With this release, NFS doors no longer show this information in the info output. Instead that information can be queried using several new admin commands:
show clients [<host>]  # show active NFSv4 clients
show pools [<pool>]  # show pools to pNFS device mapping
show proxyio # show proxy-io transfers
show transfers # show active transfers
New thread pool settings for NFS service
The NFS service provides the following new settings for controlling the message thread pool size:
nfs.cell.limits.message.threads.max=8
nfs.cell.limits.message.queue.max=1000
Log FTS-specific information
FTS, since v3.2.34, will send the Job-ID, File-ID and retry-count to dCache. Here is an example of this information: job-id=bb62f96e-23da-48c1-bd6f-e0737588733b;file-id=996117;retry=0.
How FTS provides this information varies depending on the protocol. For SRM and WebDAV, a special HTTP header is used; for FTP the information is part of the CLIENTINFO command. In all cases, the information is available in the access log (<domain>.access file).
The following shows FTS sending an SRM prepareToPut command:
level=INFO ts=2015-06-15T09:13:18.035+0200
event=org.dcache.srm.request [...] request.method=srmPrepareToPut
[..] request.token=-2147481808 status.code=SRM_SUCCESS
client-info=job-id=bb62f96e-23da-48c1-bd6f-e0737588733b;file-id=996117;retry=0
user-agent="fts_url_copy/3.2.34 gfal2/2.10.0 srm-ifce/1.23.1
gSOAP/2.7"
The following shows the same information in an FTP session:
level=INFO ts=2015-06-15T09:13:19.769+0200
event=org.dcache.ftp.response
session=door:GFTP-prometheus-AAUYiTEsOCg command="ENC{SITE
CLIENTINFO scheme=gsiftp;appname=\"fts_url_copy\";appver=\"3.2.34
(gfal2
2.10.0)\";job-id=bb62f96e-23da-48c1-bd6f-e0737588733b;file-id=996117;retry=0}"
reply="ENC{250 OK}"
The FTP session identifier (door:GFTP-prometheus-AAUYiTEsOCg in above example) allows discovery of all commands and corresponding responses for this attempt to upload a file.
The inclusion of this information allows correlation of dCache activity against FTS activity, which may prove useful when diagnosing problems.
srmGetSpaceTokens results are cached by SRM service
Clients such as FTS query the available space tokens prior to every upload. This used to cause a query message to be sent to the spacemanager service every time, with spacemanager querying its database. Since the list rarely changes, this release introduces a short-lived cache for this information.
Asynchronous open for xrootd
Pool selection in dCache is unbounded in that it may trigger staging from tape or internal replication of files. Yet many xrootd clients have very short timeouts. To avoid that clients time out during staging, dCache xrootd doors now use the asynchronous reply format of the xrootd protocol. In this format, the server immediately responds to an kXR_open request, telling the client that the actual response will be provided asynchronously at some point in the future.
Support for custom HTTP response headers
Support has been added to the webdav door and the pool so that custom HTTP response headers may be configured. To demonstrate this, the Server response header now has the value dCache/<version> where <version> is the installed dCache version.
Other changes
Increase precision of timing gauges
The precision of timing gauges used by services like srm and pnfsmanager has been improved.
Databases
Schema Management
Except for the srm and replica services, all databases in dCache are managed through the liquibase schema management library. This now also includes the spacemanager service. The SQL scripts for creating the Chimera schema by hand are no longer shipped with dCache.
Schema changes are automatically applied the first time a service using the schema is started. Such changes may also be applied manually before starting dCache using the dcache database update command. It will update the schemas of all databases used by services configured on the current node.
For even more hands-on schema management, the dcache database showUpdateSQL command was added. It outputs the SQL that would be executed if dcache database update was executed. The emitted SQL may be applied manually to the database, thereby updating the schema.
Before downgrading dCache, it is essential that schema changes are rolled back to the earlier version. This needs to be done before installing the earlier version of dCache. Schema changes can be rolled back using the dcache database rollbackToDate command. It is important to remember the date the schema changes where applied in the first place so that it can be rolled back to the version prior to the upgrade.
NOTE The nfs service does not automatically apply schema changes to Chimera - only the pnfsmanager service does that. nfs will however check whether the Chimera schema is current and refuse to start if not. One consequence of this is that if nfs and pnfsmanager run in the same domain, either nfs must be placed after pnfsmanager in the layout file or the changes must be applied manually using dcache database update.
Schema Changes
New defaults for database names and owners
The defaults for database names are now such that each logical database is stored separately. Except for Chimera, this means that each RDBMS enabled service uses its own database. The default name is that of the service, e.g. srm stores its data in a database called srm, and the spacemanager service stored its data in a database called spacemanager.
The default owner has been changed to dcache for all databases, including Chimera.
New common configuration properties control the defaults for all databases, but per service overrides are of course possible:
#  ---- Default host of RDBMS used by various services.
#
#   Various services need an RDBMS. Each service is recommended to use its
#   own logical database, but these may or may not be hosted in the same RDBMS
#   instance. This setting defines the host of the RDBMS used.
#
dcache.db.host = localhost

#  ---- Default RDBMS user account by various services.
#
dcache.db.user = dcache

#  ---- Default password of RDBMS used by various services.
#
dcache.db.password =

#  ---- Default password file for RDBMS used by various services.
#
#   Follows the format of the PostgreSQL pgpass file format. Avoids putting
#   the passwords in the dCache configuration files.
#
dcache.db.password.file =
Upon upgrade, existing sites should update the settings to match the previous setup:
srm.db.name = dcache
srm.db.user = srmdcache

spacemanager.db.name = dcache
spacemanager.db.user = srmdcache

pinmanager.db.name = dcache
pinmanager.db.user = srmdcache

transfermanagers.db.name = dcachet
transfermanagers.db.user = srmdcache

replica.db.name = replicas
replica.db.user = srmdcache

chimera.db.name = chimerac
chimera.db.user = chimera

billing.db.name = billing
billing.db.user = srmdcache

alarms.db.name = alarms
alarms.db.user = srmdcache
Chimera
Changes on Chimera can be found at Chimera / NameSpace changes.
Also, refer to New defaults for database names and owners for database changes related on Chimera.
Upgrade Procedure
Steps
1. If you use SRM, update to the latest SRM client version available.
2. Upgrade to the latest patch level release of the dCache release being in use.
3. Prior to upgrading,  run dcache check-config and fix any warnings. Information about properties marked deprecated, obsolete or forbidden in version 2.10 or earlier has been dropped in 2.13. Failing to do this before upgrading will mean that you will not receive warnings or errors for using an old property.
4. If the node relies on any databases (you may check the output of dcache database ls to recognize the services that do), then tag the current schema version by running dcache database tag dcache-2.10.
5. If you have installed any third party plugins that offer new services (that you have instantiated in the layout file), then remove these and check with the vendor for updated versions.
CMS-TFC Plugins can be downloaded from XRootD CMS-TFC Releases in dCache.org. 
Package xrootd4j-cms-plugin-1.3.7-1.noarch.rpm is actually working with dCache 2.13
ATLAS N2N Plugins can be downloaded from the WLCG Repository. 
Package dcache-xrootd-n2n-plugin-6.0.7-0.noarch.rpm  is actually working with dCache 2.13.
XRootD Monitoring plugins can be found in the WLCG Repository. 
Package dcache-plugin-xrootd-monitor-7.0.0-0.noarch.rpm is actually working with dCache 2.13
6. Run dcache services and compare the services with the table listing changed services. If any of those services are used, replace them with the suggested alternative after upgrading.
7. Ensure that Java 8 is installed as your default Java (or unique). Otherwise, please remove/substitute Java 7 & install Java 8.
8. Install the dCache 2.13 package using your package manager.
9. Reset /etc/dcache/logback.xml to the default file. How this is done depends on your package manager: Debian will ask during package installation whether you want the new version from the package (say yes). RPM will leave the new version as /etc/dcache/logback.xml.rpmnew and expects you to copy it over.
10. If you used either head, pool, or single as the layout name, you should check that the package manager hasn't renamed your layout file.
11. Run dcache check-config. You will receive an error for any forbidden property and a warning for any deprecated or obsolete property. You will receive errors about unrecognized services defined in the layout file. You will also receive information about properties not recognized by dCache - if these are typos, fix them. Fix any errors and repeat.
As a bare minimum, the following changes commonly have to be applied during this step:
Remove deprecated services. 
Replace the srmspacemanager service for spacemanager.
dcache.enable.space-reservation is set to true by default. Check if this needs to be disabled for specific services.
12. Verify that your HSM script can handle the remove command. If not, update the HSM script or disable the HSM cleaner.
Sites using Enstore will have to set cleaner.enable.hsm=false in the cleaner service.
13. If you have customized the look of the webdav door, you should reset the style to the default and reapply any customizations.
14. If you are using pCells, please update to the latest version. Check the GUI Download Page in order to see which versions work with dCache 2.13.
15. If the node relies on any databases, then update the schemas by running dcache database update.
16. Start dCache and verify that it works.
17. Run dcache check-config and fix any warnings.
Note that some properties that were previously used by several services have to be replaced with a configuration for each service type. Check the documentation in /usr/share/dcache/defaults for any property you need to change.
Also note that some properties have changed values or are inverted. The deprecated properties retain their old interpretation, however when replacing those with their new names, you have to update the value. In particular boolean properties that used to accept values like yes, no, enabled, disabled, now only accept true and false.
Frequently Asked Questions
<Question 1>
<Question 2>
.
.
.
<Question N>