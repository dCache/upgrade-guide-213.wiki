<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<html>
<head>
	<meta http-equiv="content-type" content="text/html; charset=utf-8"/>
	<title>dCache 2.13 Release Notes</title>
	<meta name="generator" content="LibreOffice 5.0.2.2 (Linux)"/>
	<meta name="created" content="00:00:00"/>
	<meta name="changed" content="2015-11-04T15:51:00.463269024"/>
	<meta name="" content=""/>
	<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
	<style type="text/css">
		@page { margin: 0.79in }
		address { color: #333333; font-family: "Helvetica Neue", "Helvetica", "Arial", sans-serif; font-size: 10pt; line-height: 142% }
		td p { margin-bottom: 0.1in; color: #333333; font-family: "Helvetica Neue", "Helvetica", "Arial", sans-serif; font-size: 10pt; line-height: 142% }
		h1 { background: transparent; text-transform: uppercase; color: #000000; letter-spacing: 1.5pt; line-height: 120% }
		h1.western { font-family: "Poiret One"; font-size: 18pt }
		h1.cjk { font-family: "Poiret One"; font-size: 27pt }
		h1.ctl { font-family: "Poiret One"; font-size: 27pt }
		p { margin-bottom: 0.1in; color: #333333; font-family: "Helvetica Neue", "Helvetica", "Arial", sans-serif; font-size: 10pt; line-height: 142% }
		h2 { text-transform: uppercase; color: #000000; letter-spacing: 1.5pt; line-height: 120% }
		h2.western { font-family: "Poiret One"; font-size: 14pt; font-style: italic; font-weight: normal }
		h2.cjk { font-family: "Poiret One"; font-size: 22pt }
		h2.ctl { font-family: "Poiret One"; font-size: 22pt }
		h3 { margin-top: 0.21in; margin-bottom: 0.1in; font-variant: normal; color: #000000; line-height: 120% }
		h3.western { font-family: "Poiret One" }
		h3.cjk { font-family: "Poiret One"; font-size: 18pt }
		h3.ctl { font-family: "Poiret One"; font-size: 18pt }
		h4 { color: #000000; line-height: 142% }
		h4.western { font-family: "Poiret One"; font-style: italic; font-weight: normal }
		h4.cjk { font-family: "Poiret One"; font-size: 13pt }
		h4.ctl { font-family: "Poiret One"; font-size: 13pt }
		pre { margin-top: 0.1in; margin-bottom: 0.08in; color: #333333; font-family: monospace, monospace }
		th p { margin-bottom: 0.1in; color: #333333; font-family: "Helvetica Neue", "Helvetica", "Arial", sans-serif; font-size: 10pt; line-height: 142% }
		a:link { color: #428bca; text-decoration: none }
		code { font-family: monospace, monospace }
		a:visited { color: #b3333a; text-decoration: none }
	</style>
</head>
<body lang="es-ES" text="#333333" link="#428bca" vlink="#b3333a" dir="ltr">
<div id="content" dir="ltr" style="background: #f9fcfc">
	<p style="margin-top: 0.17in; margin-bottom: 0.2in; line-height: 100%; page-break-after: avoid">
	<font face="Albany, sans-serif"><font size="6" style="font-size: 28pt">DCACHE
	2.13 - Upgrade GUIDE</font></font></p>
	<address style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><strong>Authors</font></font></font></strong><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974"><br/>
Gerd
	Behrmann &lt;behrmann@ndgf.org&gt;<br/>
Paul</font></font></font><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Millar</font></font></font><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">&lt;paul.millar@desy.de&gt;<br/>
Marc
	Caubet</font></font></font><font color="#656974"> </font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">&lt;mcaubet@pic.es&gt;
	</span></font></font></font>
	</address>
	<h1 class="western">About THis document</h1>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	dCache golden release upgrade guides aim to make migrating between
	golden releases easier by compiling all important information into a
	single document. The document is based on the release notes of
	versions 2.7, 2.8, 2.9 and 2.10. In contrast to the release notes,
	the guide ignores minor changes and is structured more along the
	lines of functionality groups rather than individual services.</span></font></font></font></p>
	<p><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Although
	the guide aims to collect all information required to upgrade from
	dCache 2.10 to 2.13, there is information in the release notes not
	found in this guide. The reader is advised to at least have a brief
	look at the release notes found at dCache.org.</span></font></font></font></p>
	<p><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">There
	are plenty of changes to configuration properties, default values,
	log output, admin shell commands, admin shell output, etc. If you
	have scripts that generate dCache configuration, issue shell
	commands, or parse the output of shell commands or log files, then
	you should expect that these scripts need to be adjusted. This
	document does not list all those changes.</span></font></font></font></p>
	<h1 class="western">ABOUT THIS RELEASE</h1>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">dCache
	2.13 is the sixth golden (long term support) release of dCache. The
	release will be supported at least until summer 2017. This is the
	recommended release for the second LHC run.</span></font></font></font></p>
	<p><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">As
	always, the amount of changes between this and the previous golden
	release is staggering. We have tried to make the upgrade process as
	smooth as possible, while at the same time moving the product
	forward. This means that we try to make dCache backwards compatible
	with the previous golden release, but not at the expense of changes
	that we believe improve dCache in the long run.</span></font></font></font></p>
	<p><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	most visible change when upgrading is that most configuration
	properties have been renamed, and some have changed default values.
	Many services have been renamed, split, or merged. These changes
	require work when upgrading, even though most of them are cosmetic -
	they improve the consistency of dCache and thus ease the
	configuration, but those changes do not fundamentally affect how
	dCache works.</span></font></font></font></p>
	<p><span style="display: inline-block; border: none; padding: 0in"><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dCache
	pools from version 2.10 can be mixed with services from dCache 2.13.
	This enables a staged roll-out in which non-pool nodes are upgraded
	to 2.13 first, followed by pools later. It is however recommended to
	upgrade to the latest version of 2.10 before performing a staged
	roll-out.</span></font></font></font></code></p>
	<p><span style="display: inline-block; border: none; padding: 0in"><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>Upgrading
	directly from versions prior to 2.10 is not officially supported. If
	you run versions before 2.10, we recommend upgrading to 2.10 first.
	That is not to say that upgrading directly to 2.10 is not possible,
	but we have not explicitly tested nor documented such an upgrade
	path. [-&gt; NEEDS check]</span></font></font></font></code></p>
	<p><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Downgrading
	after upgrade is not possible without manual intervention: In
	particular database schemas have to be rolled back before downgrade.
	If pools use the Berkeley DB meta data back-end, these need to be
	converted to the file back-end before downgrading and then back to
	the Berkeley DB back-end after downgrade.</span></font></font></font></p>
	<h1 class="western"><a name="executivesummary"></a>Executive summary</h1>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Highlights
	from dCache release 2.13:</span></font></font></font></p>
	<ul>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">major
		overhaul of admin interface,</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">robust
		internal delete and flush notification,</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">info-provider
		generates timestamps on published objects,</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">pool
		migration module maintains last-access-time,</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">pool
		implements strict LRU garbage collection,</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">improved
		shutdown in space-manager,</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">reserving
		space from a linkgroup may be authorised by GID,</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">better
		scalability in FTP doors,</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">new
		admin commands for nfs service,</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">recording
		of FTS-specific information,</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">xrootd
		doors support the protocol's asynchronous open.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">support
		for custom HTTP response headers</span></font></font></font></p>
	</ul>
	<h1 class="western"><a name="incompatibilities"></a>Incompatibilities</h1>
	<ul>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Java
		8 is required for running dCache 2.13. Both the Oracle JDK and
		OpenJDK are supported.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
		chimera schema is updated upon upgrade.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
		</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>admin</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">shell
		has been reimplemented and the user interface has changed.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
		</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>broadcast</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
		has been dropped and needs to be removed from the layout file.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
		</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dir</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
		has been dropped and needs to be removed from the layout file.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
		</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>loginbroker</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
		has been dropped and needs to be removed from the layout file.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Support
		for JMS brokers (ActiveMQ and OpenMQ) has been removed.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Support
		for Terracotta load balancing has been removed.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
		</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>httpd</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
		reads certificates from </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>/etc/grid-security</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">and
		no longer uses Java Key Store files.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
		</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dcache
		import</font></font></font></code><font color="#656974"> </font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">commands
		have been removed.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pnfsmanager</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">and
		</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>cleaner</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">services
		need to be configured according to the presence of a </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>replica</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">or
		</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">dCache
		now defaults to expect a </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service.
		If not present, several services need to be configured not to
		expect a </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
		default cell name of the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
		was changed from </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>SrmSpaceManager</font></font></font></code><font color="#656974">
		</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">to
		</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>SpaceManager</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
		default database names and owners for all services have changed.</span></font></font></font></p>
		<li/>
<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
		pool Berkeley DB meta data format has changed. No change is
		required upon upgrading, but downgrading is not possible without
		explicitly converting the format.</span></font></font></font></p>
	</ul>
	<h1 class="western">SErvices</h1>
	<p><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">This</span></font></font></font>
	<span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">section
	describes renamed, collapsed, split, and removed services. A summary
	of the changes is contained in the following table.</span></font></font></font></p><a name="tab:services"></a><center>
		<table width="80%" cellpadding="2" cellspacing="0" style="page-break-before: auto; page-break-after: auto; page-break-inside: auto">
			<col width="79*">
			<col width="177*">
			<thead>
				<tr>
					<th width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Service</font></font></p>
					</th>
					<th width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Configuration
						/ Remark</font></font></p>
					</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>admin</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">New
						admin interface. Add '-s legacy' to use old method.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>broadcast</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Service
						removed</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>loginbroker</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Service
						removed</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>dir</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Service
						removed</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>httpd</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">JGlobus
						for TLS. Support for multiple httpd instances.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>pnfsmanager</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>spacemanager</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><code><font color="#333333"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Default
						dcache.enable.space-reservation=true </font></font></font></code>
						</p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>srmspacemanager</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">It
						has been renamed to “spacemanager”</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>acl</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>dummy-prestager</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>webadmin</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>hopping</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>srm-loginbroker</i></font></font></p>
					</td>
					<td width="69%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">srm-loginbroker
						can be removed from the layout</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="31%" style="border: none; padding: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt"><i>gsi-pam</i></font></font></p>
					</td>
					<td width="69%" style="border: none; padding: 0in">
						<p align="center"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">most
						likely you can drop this service from the layout</font></font></p>
					</td>
				</tr>
			</tbody>
		</table>
	</center>
	<h2 class="western"><br/>
<br/>

	</h2>
	<h2 class="western">Removed Services</h2>
	<h3 class="western">BroadCast Service</h3>
	<h4 class="western"><a name="broadcastservicereplacedbypublish-subscribemessaging"></a>
	Broadcast service replaced by publish-subscribe messaging</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>broadcast</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	is no longer supported and must be removed from the layout file on
	upgrade.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	functionality of the broadcast service have been replaced by an
	integrated multicast ability in the cell messaging system. Sending
	cells </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><em>publish</font></font></font></em><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">messages
	on a common </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><em>topic</font></font></font></em><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">while
	receiving cells </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><em>subscribe</font></font></font></em><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">to
	these topics. The topic is a regular cell address and is analogous
	to a multicast group in networking. This cell address is not bound
	to any particular cell. Instead the new TOPIC route directs messages
	published to a topic to all subscribers.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	system is transparent and does not require any configuration.</span></font></font></font></p>
	<h3 class="western">LoginBroker service</h3>
	<h4 class="western"><a name="loginbrokerservicereplacedbypublish-subscribemessaging"></a>
	LoginBroker service replaced by publish-subscribe messaging</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>loginbroker</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	is no longer supported. This service acted as a directory service
	for doors and was used by </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">,
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>info</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">,
	and </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>httpd</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">to
	find doors. The functionality has been replaced by publish-subscribe
	messaging.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">To
	control which doors are used by </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">,
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>httpd</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">and
	the info provider, a new tag system has been introduced. Doors may
	be tagged by setting the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>*.loginbroker.tags</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">property,
	and the consuming services may in turn filter doors by those tags.
	E.g. will only use doors that has one of the tags defined by
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm.protocols.tags</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">By
	default, the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	only uses doors tagged as </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">and
	the info-provider only publishes doors tagged as </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>glue</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.
	By default, all doors are tagged as both </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">and
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>glue</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">As
	part of this change, both the publishing and consuming services have
	been extended with several new </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>lb</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">commands.
	Doors can dynamically change the tags they publish, as well as stop
	publishing read or write capabilities (thus preventing SRM from
	using those doors). Similarly, consuming services like </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">have
	been extended with commands to list collected information about
	doors:</span></font></font></font></p>
	<pre><span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>lb disable [-read] [-write]  # suspend publishing capabilities</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>lb enable [-read] [-write]  # resume publishing capabilities</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>lb ls [-l] [-protocol=&lt;string&gt;]&lt;...&gt;  # list collected login broker information</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>lb set tags &lt;tags&gt;&lt;...&gt;  # set published tags</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>lb set threshold &lt;load&gt;  # set threshold load for OOB updates</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>lb set update &lt;seconds&gt;  # set login broker update frequency</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>lb update # refresh login broker information</span></font></font></font></code></pre><h4 class="western">
	LoginBroker configuration</h4>
	<p><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Login
	broker subscribe can be defined on each door. Global setting are
	defined in the d</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>cache.properties</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">as
	follows:</span></font></font></font></p>
	<pre><span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># ---- Topic for loginbroker update</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># Doors periodically publish information about themselves on this topic, and other</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># services subscribe to this topic to discover doors.</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>dcache.loginbroker.update-topic = LoginBrokerTopic</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># ---- Topic for requesting loginbroker updates</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># Doors that publish loginbroker information subscribe to this topic to receive</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># update requests. Services that want to discover doors on demand publish a request</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># on this topic.</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>dcache.loginbroker.request-topic = LoginBrokerRequestTopic</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># ---- Tags doors will publish</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># Tags allow subscribers of loginbroker information to filter doors. The tags are</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># published as part of the information sent to the loginbroker topic, and collected</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># by subscribers such as the info service. Typical use cases are to restrict the</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># doors that are used by srm or published by the info-provider. See srm.protocols.tags</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># for further details.</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>dcache.loginbroker.tags = glue,srm</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># ---- How often a door publishes loginbroker information</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># The time between two regular loginbroker updates.</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>dcache.loginbroker.update-period = 5</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>(one-of?MILLISECONDS|SECONDS|MINUTES|HOURS|DAYS)dcache.loginbroker.update-period.unit = SECONDS</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># ---- Threshold for load changes in a door to trigger loginbroker updates</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># The loginbroker information published by doors contains information about</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># the current load of a door. If the load changes rapidly, then a</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># door may updates its registration before the next scheduled update</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># time. This parameter specifies the fraction of the load that</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code># triggers an update.</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>dcache.loginbroker.update-threshold = 0.1</span></font></font></font></code></pre><h3 class="western">
	Dir service</h3>
	<h4 class="western">dir service removed → DCAP directory service
	is auto instantiated</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dir</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	used by DCAP to provide directory listing has been removed. The
	corresponding cell is now automatically instantiated whenever a DCAP
	door is created. Upon upgrade, the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dir</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	must be removed from the layout file.</span></font></font></font></p>
	<h3 class="western">Other removed services</h3>
	<h4 class="western"><a name="supportforjmsremoved"></a>Support for
	JMS removed</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Several
	years ago, an alternative messaging system based on the Java
	Messaging Services specification was introduced in dCache. This
	allowed external message brokers like ActiveMQ and OpenMQ to be used
	with dCache. This feature never caught on and we have removed all
	support for JMS.</span></font></font></font></p>
	<h4 class="western"><a name="supportforterracottaremoved"></a>Support
	for Terracotta removed</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	has supported a load-balancing system called Terracotta. This system
	supported running multiple SRM instances in a load-balancing setup.
	To our knowledge, this system has never been utilized by any site,
	and our internal evaluation showed that the overhead was relatively
	large. To avoid wasting developer resources on an unused feature,
	all support for Terracotta has been removed</span></font></font></font></p>
	<h4 class="western">'dcache import' command removed</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Since
	certificates no longer need to be imported into Java Keystore files,
	the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dcache
	import</font></font></font></code><font color="#656974"> </font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">commands
	have been removed from the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dcache</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">script.</span></font></font></font></p>
	<h2 class="western">WHAT's NEW</h2>
	<h3 class="western">Admin service</h3>
	<h4 class="western"><a name="adminshellgotmajorfacelift"></a>Admin
	shell got major face lift</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	admin shell has been reworked entirely. We have taken several design
	cues from the PostgreSQL shell,l </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>psql</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">,
	that most dCache admins are familiar with.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Most
	notably, the command set is syntactically divided into built-in
	commands affecting the shell itself and commands sent to connected
	dCache cells. The former are all prefixed with a backslash while the
	latter are not. This syntactic separation means that the shell
	commands are available at any time, even when connected to a cell.
	E.g. the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>cd</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">command
	got replaced by </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>\c</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">,
	allowing one to connect to a different cell without first having to
	disconnect from the current cell. Thus there is no need for a </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>..</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">command.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	shell provides built-in help for the shell commands using </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>\?</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.
	This help is separate from the regular help output of the connected
	cell. The latter is available using the new </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>\h</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">command
	(the classic </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>help</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">command
	still works, but will not provide color highlighting).</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">All
	built-in shell commands provide full tab completion, including for
	the arguments. E.g. </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>\c</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">provides
	tab completion on the cell name; it will complete on all well-known
	cells, all local cells of the domain of the connected cell, and on
	domain names of fully qualified addresses.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	new </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>\l</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">command
	lists cells. By default it lists well known cells and cells of the
	domain of the connected cell. Wildcards for fully qualified
	addresses however match all cells, e.g. </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>\l
	p*@*</font></font></font></code><font color="#656974"> </font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">lists
	all cells starting with the letter </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><em>p</font></font></font></em><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">(</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>\l
	p*@</font></font></font></code><font color="#656974"> </font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">is
	a shorthand for the same); and </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>\l
	*@fooBar</font></font></font></code><font color="#656974"> </font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">lists
	all cells of domain </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>fooBar</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">(with
	the shorthand </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>\l
	@fooBar</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">).</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">As
	part of the face lift, both the shell prompt and the welcome message
	got updated. The prompt is partially configurable using the new
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>admin.prompt</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">property.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	old shell provided several utility commands at the &quot;root&quot;
	level. These commands are no longer supported, but most of them can
	be mimicked using some of the new commands introduced.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">We
	provide a brief summary of the new commands in the tables below, as
	well as a comparison of the old and new commands.</span></font></font></font></p>
	<p align="left" style="margin-bottom: 0in"><br/>

	</p>
	<p align="center" style="margin-bottom: 0in">Cell address wildcards</p>
	<p align="center" style="margin-bottom: 0in"><br/>

	</p>
	<center>
		<table width="45%" cellpadding="2" cellspacing="0">
			<col width="78*">
			<col width="178*">
			<thead>
				<tr>
					<th width="30%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left">Pattern</p>
					</th>
					<th width="70%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left">Meaning</p>
					</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td width="30%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Courier New, monospace">cell@domain</font></p>
					</td>
					<td width="70%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left">Fully qualified cell address.</p>
					</td>
				</tr>
				<tr>
					<td width="30%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Courier New, monospace">cell</font></p>
					</td>
					<td width="70%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left">Well known cell.</p>
					</td>
				</tr>
				<tr>
					<td width="30%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Courier New, monospace">GLOB@domain</font></p>
					</td>
					<td width="70%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left">All cells matching GLOB in domain.</p>
					</td>
				</tr>
				<tr>
					<td width="30%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Courier New, monospace">cell@GLOB</font></p>
					</td>
					<td width="70%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left">All cells called cell in any domain matching
						GLOB.</p>
					</td>
				</tr>
				<tr>
					<td width="30%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Courier New, monospace">cell@</font></p>
					</td>
					<td width="70%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left">Short for cell@*, i.e. any cell called cell in
						any domain.</p>
					</td>
				</tr>
				<tr>
					<td width="30%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Courier New, monospace">@domain</font></p>
					</td>
					<td width="70%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left">Short for *@domain, i.e. any cell in the domain
						called domain. 
						</p>
					</td>
				</tr>
				<tr>
					<td width="30%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Courier New, monospace">@</font></p>
					</td>
					<td width="70%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left">Short for *@*, i.e. any cell in the entire
						system.</p>
					</td>
				</tr>
				<tr>
					<td width="30%" style="border: none; padding: 0in">
						<p align="left"><font face="Courier New, monospace">*@domain1:cell@domain2</font></p>
					</td>
					<td width="70%" style="border: none; padding: 0in">
						<p align="left">Source routed cell path. The asterix is not a
						wildcard!</p>
					</td>
				</tr>
			</tbody>
		</table>
	</center>
	<p align="left" style="margin-bottom: 0in"><br/>

	</p>
	<p align="center" style="margin-bottom: 0in">Admin shell commands
	illustrated</p>
	<p align="center" style="margin-bottom: 0in"><br/>

	</p>
	<center>
		<table width="48%" cellpadding="2" cellspacing="0" style="page-break-before: auto; page-break-after: auto; page-break-inside: auto">
			<col width="58*">
			<col width="198*">
			<thead>
				<tr>
					<th width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Command</font></font></p>
					</th>
					<th width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Meaning</font></font></p>
					</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\?</font></font></font></code></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Show
						a summary of shell commands.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\?</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">CMD</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Show
						help of shell command CMD.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\h</font></font></font></code></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Show
						a summary of commands of connected cell.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\h</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">CMD</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Show
						help of command CMD of connected cell.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\c</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">CELL</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Connect
						to well-known cell.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\c</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">CELL@DOMAIN</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Connect
						to fully qualified cell.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\c</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">CELL
						USER</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Connect
						to cell as user.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\l</font></font></font></code></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">List
						all well-known cells and cells local to the currently connected
						domain.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\l</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">GLOB</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">List
						all cells matching the cell wildcard.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\q</font></font></font></code></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Quit
						shell.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\s</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">CELL
						CMD</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Send
						CMD to cell.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\s</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">CELL1,CELL2
						CMD</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Send
						CMD to cell1 and cell2.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\s</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">GLOB
						CMD</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Send
						CMD to all cells matching the cell wildcard.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\sn</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">CMD</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Send
						CMD to pnfs manager (name space).</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\sp</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">CMD</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Send
						CMD to pool manager.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\sl</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">PATH
						CMD</font></font></font></p>
					</td>
					<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Send
						CMD to all pools containing the file described by PATH.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="23%" style="border: none; padding: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\sl</font></font></font></code><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">PNFSID
						CMD</font></font></font></p>
					</td>
					<td width="77%" style="border: none; padding: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Send
						CMD to all pools containing the file described by PATH.</font></font></p>
					</td>
				</tr>
			</tbody>
		</table>
	</center>
	<p align="left" style="margin-bottom: 0in"><br/>

	</p>
	<p align="center" style="margin-bottom: 0in">Keyboard shortcuts</p>
	<p align="center" style="margin-bottom: 0in"><br/>

	</p>
	<center>
		<table width="21%" cellpadding="2" cellspacing="0" style="page-break-before: auto; page-break-after: auto; page-break-inside: auto">
			<col width="31*">
			<col width="225*">
			<thead>
				<tr>
					<th width="12%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Key</font></font></p>
					</th>
					<th width="88%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Meaning</font></font></p>
					</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td width="12%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">^C</font></font></p>
					</td>
					<td width="88%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Interrupt
						currently running command.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="12%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">^D</font></font></p>
					</td>
					<td width="88%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Quit
						shell.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="12%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">^R</font></font></p>
					</td>
					<td width="88%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Search
						history.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="12%" style="border: none; padding: 0in">
						<p align="left"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">TAB</font></font></p>
					</td>
					<td width="88%" style="border: none; padding: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Complete
						command or argument.</font></font></p>
					</td>
				</tr>
			</tbody>
		</table>
	</center>
	<p align="left" style="margin-bottom: 0in"><br/>

	</p>
	<p align="center" style="margin-bottom: 0in">Tricks</p>
	<p align="center" style="margin-bottom: 0in"><br/>

	</p>
	<center>
		<table width="59%" cellpadding="2" cellspacing="0" style="page-break-before: auto; page-break-after: auto; page-break-inside: auto">
			<col width="131*">
			<col width="125*">
			<thead>
				<tr>
					<th width="51%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Command</font></font></p>
					</th>
					<th width="49%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">What
						it does</font></font></p>
					</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td width="51%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\s
						System@ kill System</font></font></font></code></p>
					</td>
					<td width="49%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Restart
						all domains.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="51%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\sl
						/path/to/file rep ls $1</font></font></font></code></p>
					</td>
					<td width="49%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">List
						all replicas of the file.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="51%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\sl
						/path/to/file rep rm $1</font></font></font></code></p>
					</td>
					<td width="49%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Remove
						all removable replicas of the file.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="51%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\sl
						/path/to/file rep set sticky -o=me -l=60000 $1</font></font></font></code></p>
					</td>
					<td width="49%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Add
						a 60s sticky bit owner by me to all replicas of the file.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="51%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\sn
						cacheinfoof /path/to/file</font></font></font></code></p>
					</td>
					<td width="49%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Get
						cache locations of the file.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="51%" style="border: none; padding: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">\sn
						cacheinfoof /path/to/file</font></font></font></code></p>
					</td>
					<td width="49%" style="border: none; padding: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Get
						cache locations of the file.</font></font></p>
					</td>
				</tr>
			</tbody>
		</table>
	</center>
	<p align="left" style="margin-bottom: 0in"><br/>

	</p>
	<p align="center" style="margin-bottom: 0in">Replacements for legacy
	commands</p>
	<p align="center" style="margin-bottom: 0in"><br/>

	</p>
	<center>
		<table width="84%" cellpadding="2" cellspacing="0" style="page-break-before: auto; page-break-after: auto; page-break-inside: auto">
			<col width="102*">
			<col width="86*">
			<col width="68*">
			<thead>
				<tr>
					<th width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Old</font></font></p>
					</th>
					<th width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</th>
					<th width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Remark</font></font></p>
					</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">flags
						ls</font></font></font></code><font color="#333333"> </font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">file</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Output
						format is different.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">flags
						remove</font></font></font></code><font color="#333333"> </font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">file</font></font></font></em><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">key</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">flags
						set</font></font></font></code><font color="#333333"> </font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">file</font></font></font></em><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">key</font></font></font></em><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">value</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">getpoolbylink</font></font></font></code></p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">modify
						poolmode enable</font></font></font></code><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pool</font></font></font></em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">[,</font></font></font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pool</font></font></font></em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">?]</font></font></font></p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">modify
						poolmode disable</font></font></font></code><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pool</font></font></font></em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">[,</font></font></font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pool</font></font></font></em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">?][</font></font></font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">code</font></font></font></em><font color="#333333">
						</font><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">[</font></font></font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">message</font></font></font></em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">]]
						[</font></font></font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">options</font></font></font></em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">]</font></font></font></p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">p2p</font></font></font></code><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pnfsid</font></font></font></em><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">source</font></font></font></em><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">target</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">p2p</font></font></font></code><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pnfsid</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">The
						new form is non-blocking.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pnfs
						map</font></font></font></code><font color="#333333"> </font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">path</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">quota
						query</font></font></font></code></p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">repinfoof</font></font></font></code><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">file</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Output
						format is different.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">set
						deletable</font></font></font></code><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pnfsid</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">Note
						that neither form touches the sticky bit.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">set
						sticky</font></font></font></code><font color="#333333"> </font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">file</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">set
						sticky</font></font></font></code><font color="#333333"> </font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pnfsid</font></font></font></em><font color="#333333">
						</font><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">-target=</font></font></font></code><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pool</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">No
						equivalent command when using path.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">set
						unsticky</font></font></font></code><font color="#333333"> </font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">file</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">set
						unsticky</font></font></font></code><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pnfsid</font></font></font></em><font color="#333333">
						</font><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">-target=</font></font></font></code><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pool</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">No
						equivalent command when using path.</font></font></p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">uncache</font></font></font></code><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">file</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border-top: none; border-bottom: 1px solid #000000; border-left: none; border-right: none; padding-top: 0in; padding-bottom: 0.02in; padding-left: 0in; padding-right: 0in">
						<p align="left"><br/>

						</p>
					</td>
				</tr>
				<tr>
					<td width="40%" style="border: none; padding: 0in">
						<p align="left"><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">uncache</font></font></font></code><font color="#333333">
						</font><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pnfsid</font></font></font></em><font color="#333333">
						</font><code><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">-target=</font></font></font></code><em><font color="#333333"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt">pool</font></font></font></em><font color="#333333">
						</font>
						</p>
					</td>
					<td width="34%" style="border: none; padding: 0in">
						<p align="left"><br/>

						</p>
					</td>
					<td width="27%" style="border: none; padding: 0in">
						<p align="left"><font face="Helvetica Neue, Helvetica, Arial, sans-serif"><font size="2" style="font-size: 10pt">No
						equivalent command when using path.</font></font></p>
					</td>
				</tr>
			</tbody>
		</table>
	</center>
	<h4 class="western"><a name="adminshellprovidesbetterscriptingsupport"></a>
	Admin shell provides better scripting support</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	new admin shell detects whether it is connected to a pseudo
	terminal. If it isn't, it typically means the input and output are
	redirected such as when connecting from a script. In this case the
	admin shell disables all styling: No welcome message, no prompt, no
	echo, no color highlighting, no command history. This makes it much
	easier to script the admin shell.</span></font></font></font></p>
	<h4 class="western"><a name="adminshellautomaticallycreateshistoryfile"></a>
	Admin shell automatically creates history file</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Admin
	shell has had support for persistent command history for a long
	time. This feature was however only enabled if one manually created
	the file used to store the command history. This file is now created
	automatically if it doesn't exist.</span></font></font></font></p>
	<h4 class="western"><a name="newlegacysubsystemprovidescompatibilitywitholdscripts"></a>
	New legacy subsystem provides compatibility with old scripts</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">To
	support old scripts, the old shell is available as the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>legacy</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">ssh
	subsystem. One can connect to this subsystem by adding the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>-s
	legacy</font></font></font></code><font color="#656974"> </font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">option
	to the ssh command line.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">We
	do however recommend that scripts are updated to use the new shell.</span></font></font></font></p>
	<h4 class="western"><a name="adminnolongerhard-codescelladdresses"></a>
	Admin no longer hard-codes cell addresses</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Several
	new properties allow communication details to be configured:</span></font></font></font></p>
	<pre><span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>admin.service.poolmanager=${dcache.service.poolmanager}</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>admin.service.poolmanager.timeout=30000</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>(one-of?MILLISECONDS|SECONDS|MINUTES|HOURS|DAYS)admin.service.poolmanager.timeout.unit=MILLISECONDS</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>admin.service.spacemanager=${dcache.service.spacemanager}</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>admin.service.spacemanager.timeout=30000</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>(one-of?MILLISECONDS|SECONDS|MINUTES|HOURS|DAYS)admin.service.spacemanager.timeout.unit=MILLISECONDS</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>admin.service.pnfsmanager=${dcache.service.pnfsmanager}</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>admin.service.pnfsmanager.timeout=30000</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>(one-of?MILLISECONDS|SECONDS|MINUTES|HOURS|DAYS)admin.service.pnfsmanager.timeout.unit=MILLISECONDS</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>admin.service.acm=${dcache.service.acm}</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>admin.service.acm.timeout=30000</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>(one-of?MILLISECONDS|SECONDS|MINUTES|HOURS|DAYS)admin.service.acm.timeout.unit=MILLISECONDS</span></font></font></font></code></pre><h4 class="western">
	<a name="manyadminshellcommandsnowaccepthexandoctalvalues"></a>Many
	admin shell commands now accept hex and octal values</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Many
	admins shell commands now accept hexadecimal and octal numeric
	arguments. Hexdecimal arguments must be prefixed by </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>0x</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">and
	octal arguments by </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>0</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.</span></font></font></font></p>
	<h4 class="western"><a name="improvedpcellscompatibility"></a>Improved
	pcells compatibility</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Several
	changes have been made to simplify maintaining compatibility with
	the pcells GUI. As part of these changes, the admin service now
	redirects pcells requests to the appropriate dCache cell, allowing
	pcells to be used even if </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pnfsmanager</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">,
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>poolmanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">or
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">use
	non-default names.</span></font></font></font></p>
	<h4 class="western"><a name="improvedcellmessagecommunication"></a>Improved
	cell message communication</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	internal cell communication has been heavily restructured. Most of
	these changes are internal and - except for maybe minor latency
	improvements - are invisible to the user. There are however also
	several bug fixes to corner cases, as well as improvements in
	logging and routing failure handling. One may observe more routing
	errors being logged; such errors happened in previous versions too,
	but were not always logged.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Several
	changes to the message routing logic were made. These changes mostly
	affect non-default topologies, enabling use cases not possible in
	previous versions. When matured, these use cases will be documented
	separately.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Route
	maintenance logic has been updated. The most immediately observable
	changes are the new output format of the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>route</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">command
	in the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>System</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">cell,
	the fact that route deletion requires the full route to be
	specified, and that duplicate routes are allowed (messages are
	routed through the first route that matches).</span></font></font></font></p>
	<h4 class="western"><a name="adminpingcommandprovidesrtt"></a>Admin
	ping command provides RTT</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>ping</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">command
	in the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>System</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">cell
	is now blocking and measures the round trip time.</span></font></font></font></p>
	<h3 class="western">WebDAV changes</h3>
	<h4 class="western"><a name="supportformultiplehttpdinstances"></a>Support
	for multiple httpd instances</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">With
	the improved pcells decoupling from dCache, it is now possible to
	have several </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>httpd</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">services
	in the same dCache instance. One needs to give each a unique name,
	but that's the only configuration tweak needed.</span></font></font></font></p>
	<h4 class="western"><a name="httpdusesjglobusforcertificatehandling"></a>
	httpd uses JGlobus for certificate handling</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">When
	hosting the webadmin service, </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>httpd</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">supports
	HTTP over TLS. dCache now uses JGlobus for TLS, or more
	specifically, for the certificate handling required for TLS. The
	immediate consequence is that one no longer has to import host and
	CA certificates into a Java Keystore file. The </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>httpd</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	can now read those directly from your </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>/etc/grid-security</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">directory.</span></font></font></font></p>
	<h3 class="western"><a name="robustdeletenotificationforspacemanagerreplicaandpinmanager"></a>
	Robust delete notification for spacemanager, replica, and pinmanager</h3>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">,
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>replica</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">,
	and </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pinmanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">services
	rely on receiving notifications for when files are deleted.
	Previously, these were sent by both </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pnfsmanger</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">and
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>cleaner</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">,
	but both used unreliable notifications. This in particular affected
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">:
	If the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">was
	shut down while </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pnfsmanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">or
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>cleaner</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">were
	running, the services could quickly get out of sync, resulting in
	leaked files in </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">This
	notification has now been replaced by a robust notification from
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>cleaner</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.
	The deleted file is not removed from the trash table until the
	receiving services have been notified and have confirmed the
	notification. Whether the notification is send is controlled by the
	new </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>cleaner.enable.space-reservation</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">and
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>cleaner.enable.replica</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">settings.
	These settings must be in sync with whether space management or
	replica management is used in this dCache instance.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">It
	is assumed that every dCache instance has a </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pinmanager</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.
	If you don't have one, the easiest solution is to add this service
	upon upgrade.</span></font></font></font></p>
	<h3 class="western">SpaceManager changes</h3>
	<h4 class="western"><a name="robustflushnotificationforspacemanager"></a>
	Robust flush notification for spacemanager</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Similar
	to the delete notification, the unreliable flush notification
	previously sent by pools was replaced by a reliable notification
	from </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pnfsmanager</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.
	The new </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pnfsmanager.enable.space-reservation</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">controls
	whether these notifications are sent. One consequence is that if
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">is
	down, flush to tape will halt.</span></font></font></font></p>
	<h4 class="western"><a name="dcacheexpectsspacemanagerbydefault"></a>
	dCache expects spacemanager by default</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	defaults have changed such that it is assumed that space
	reservations are supported unless explicitly disabled. In other
	words, the property </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dcache.enable.space-reservation</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">now
	defaults to true.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">This
	change has been made because it is a safer default. In a system
	without space management, forgetting to set the above property to
	false simply results in a non-functioning system. In a system with
	space management, forgetting to set this property to true results in
	lost notifications, causing silent database inconsistencies. Thus
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>true</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">is
	the safer default.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Sites
	without space manager will have to set
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dcache.enable.space-reservation</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">to
	false on all doors and other head nodes.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">As
	before, one has to have a </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">instance
	in the layout file to support space reservations. The change in
	defaults is merely whether the rest of dCache expects space manager
	to be running or not.</span></font></font></font></p>
	<h4 class="western">Space manager has been renamed</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	default space manager name has been changed to </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>SpaceManager</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.
	In previous versions, the default was </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>SrmSpaceManager</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">,
	but since the space manager service is independent of the SRM
	service, this name was misleading. For compatibility, a temporary
	alias was added to allow the admin service to use both names.</span></font></font></font></p>
	<h4 class="western"><a name="spacemanagersupportslessintrusivelinkgroupupdatecommand"></a>
	Space manager supports less intrusive link group update command</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	space manager </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>update
	link groups</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">command
	no longer blocks the space manager while the link groups are
	updated. The command returns once the updated information is being
	used.</span></font></font></font></p>
	<h4 class="western"><a name="improvedshutdownlogicinspacemanager"></a>
	Improved shutdown logic in space manager</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">If
	space manager discards requests during shutdown, the requesting
	service is now notified about the discarded messages. This allows
	for faster recovery after a space manager service restart.</span></font></font></font></p>
	<h4 class="western"><a name="linkgroupauthorizationbygid"></a>Link
	group authorization by GID</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	link group authorization file now supports authorization by GID.
	This allows space manager to be use with anonymous protocols like
	plain DCAP, plain xrootd and plain NFS.</span></font></font></font></p>
	<h4 class="western"><a name="spacemanagerprovidesbetterselectfailures"></a>
	Space manager provides better select failures</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Space
	manager now provides better error messages when unable to find a
	suitable link group of write pool. It also provides better error
	code to distinguish permission and configuration errors from other
	errors. Doors like DCAP, NFS and FTP make use of these error codes
	to decide whether to retry requests or which error codes to send to
	clients.</span></font></font></font></p>
	<h3 class="western">InfoProvider changes</h3>
	<h4 class="western"><a name="infoprovidersupportsconfigurableservicenames"></a>
	Info provider supports configurable service names</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	names of the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pinmanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">and
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>poolmanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">services
	used by the info provider are now configurable.</span></font></font></font></p>
	<h4 class="western"><a name="infoprovidergeneratestimestampattributes"></a>
	Info provider generates timestamp attributes</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Info
	provider now adds a </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>GLUE2EntityCreationTime</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">attribute
	to all the GLUE 2 entities it creates.</span></font></font></font></p>
	<h3 class="western">PinManager changes</h3>
	<h4 class="western"><a name="pinmanagerprovidesbettererrormessages"></a>
	Pinmanager provides better error messages</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Pin
	manager now distinguishes between several different causes for
	failing to pin a file.</span></font></font></font></p>
	<h3 class="western">PoolManager &amp; Pool changes</h3>
	<h4 class="western"><a name="poolmigrationmodulemaintainslastaccesstime"></a>
	Pool migration module maintains last access time</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	new </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>-atime</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">option
	to the migration commands allow migrated files to keep the original
	access time. This allows the garbage collection order to be
	maintained.</span></font></font></font></p>
	<h4 class="western"><a name="poolgarbagecollectorimplementsstrictlru"></a>
	Pool garbage collector implements strict LRU</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Previous
	versions of the sweeper implemented an approximation of
	least-recently-used (LRU). Starting with version 2.13 it implements
	real LRU.</span></font></font></font></p>
	<h4 class="western"><a name="newpoolsafe-guardsincaseofrepositoryerrors"></a>
	New pool safe-guards in case of repository errors</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Additional
	safe guards to automatically disable a pool in case of fatal errors
	have been added. A pool will now also stop flushing files to tape if
	it has been marked dead.</span></font></font></font></p>
	<h4 class="western"><a name="betterhttperrorhandlinginpools"></a>Better
	HTTP error handling in pools</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Previous
	versions would disconnect the client on every error. Starting with
	version 2.13, the pool will try to keep the connection alive.</span></font></font></font></p>
	<h4 class="western">Pool Berkeley DB meta data format change</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	Berkeley DB library used by pools for meta data has been upgraded.
	The update is forward compatible in that the new version can read
	the old meta data. However once upgraded, the pool cannot be
	downgraded to previous versions. If a downgrade is required, the
	meta data needs to first be converted to the file backend before the
	downgrade, and then back to the db backend after the downgrade.</span></font></font></font></p>
	<h4 class="western"><a name="asynchronouspoolselection"></a>Asynchronous
	pool selection</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Pool
	selection requests in doors may now be asynchronous, meaning the
	door does not need to maintain a thread for the duration of pool
	selection. This is currently only utilized by the FTP door.</span></font></font></font></p>
	<h4 class="western"><a name="poolhsmcommandsprovidehelpfulerrormessages"></a>
	Pool HSM commands provide helpful error messages</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Thanks
	to Onno Zweers from SARA for contributing a patch that allows the
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>hsm
	set</font></font></font></code><font color="#656974"> </font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">and
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>hsm
	unset</font></font></font></code><font color="#656974"> </font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">commands
	to provide more helpful error messages.</span></font></font></font></p>
	<h3 class="western">Chimera / NameSpace changes</h3>
	<h4 class="western"><a name="chimeracleansoldleakedtaginodesuponupgrade"></a>
	Chimera cleans old leaked tag inodes upon upgrade</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">A
	bug in Chimera caused tag inodes to be leaked upong directory
	deletion. The bug was fixed in 2.10, however to reduce the impact of
	the fix, already leaked inodes were not deleted. When upgrading to
	2.13, such inodes are automatically removed. Depending on the number
	of tag inodes, this procedure may take a while (from minutes to
	hours).</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">As
	always, if an </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>nfs</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	has been placed ahead of the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pnfsmanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	in a domain, the database schema update has to be triggered manually
	by running </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dcache
	database update</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">before
	starting dCache.</span></font></font></font></p>
	<h4 class="western">Chimera relaxes permission checks on stat</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">In
	compliance with POSIX, Chimera no longer requires execute
	permissions for the containing directory to stat a file.</span></font></font></font></p>
	<h4 class="western">Name space services provides timing gauges for
	Chimera calls</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>info</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">command
	of the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pnfsmanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	has been extended to provide timing information for Chimera calls.</span></font></font></font></p>
	<h3 class="western">Door changes</h3>
	<h4 class="western">Unified mover timeout handling in doors</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Doors
	have several timeouts related to starting a mover on a pool, however
	the precise semantics were not unified. With this version, all doors
	use common timeout concepts for pool selection, mover creation and
	mover queuing.</span></font></font></font></p>
	<h4 class="western"><a name="timinggaugessupportasynchronousprocessing"></a>
	Timing gauges support asynchronous processing</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">provides
	gauges for measuring the executing time of various request. Some of
	these requests are asynchronous and as a result appeared to be much
	faster than they really are. The gauges have now been extended to
	support asynchronous processing and the measured time now reflects
	the true processing time of such request.</span></font></font></font></p>
	<h4 class="western">New admin commands for NFS service</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Previous
	versions showed information about all transfers, pools and clients
	as part of its info output. This tended to clutter the output and
	also caused a lot of unnecessary information to be collected by the
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>info</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">With
	this release, NFS doors no longer show this information in the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>info</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">output.
	Instead that information can be queried using several new admin
	commands:</span></font></font></font></p>
	<pre><span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>show clients [</font></font></font></code><font color="#656974"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>&lt;host&gt;</font></font></font></code><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>]  # show active NFSv4 clients</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>show pools [</font></font></font></code><font color="#656974"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>&lt;pool&gt;</font></font></font></code><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>]  # show pools to pNFS device mapping</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>show proxyio # show proxy-io transfers</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>show transfers # show active transfers</span></font></font></font></code></pre><h4 class="western">
	New thread pool settings for NFS service</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	NFS service provides the following new settings for controlling the
	message thread pool size:</span></font></font></font></p>
	<pre><span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>nfs.cell.limits.message.threads.max=8</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>nfs.cell.limits.message.queue.max=1000</span></font></font></font></code></pre><h4 class="western">
	Log FTS-specific information</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">FTS,
	since v3.2.34, will send the Job-ID, File-ID and retry-count to
	dCache. Here is an example of this information:
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>job-id=bb62f96e-23da-48c1-bd6f-e0737588733b;file-id=996117;retry=0</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">How
	FTS provides this information varies depending on the protocol. For
	SRM and WebDAV, a special HTTP header is used; for FTP the
	information is part of the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>CLIENTINFO</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">command.
	In all cases, the information is available in the access log
	(</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>&lt;domain&gt;.access</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">file).</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	following shows FTS sending an SRM </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>prepareToPut</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">command:</span></font></font></font></p>
	<pre><span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>level=INFO ts=2015-06-15T09:13:18.035+0200</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>event=org.dcache.srm.request [...] request.method=srmPrepareToPut</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>[..] request.token=-2147481808 status.code=SRM_SUCCESS</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>client-info=job-id=bb62f96e-23da-48c1-bd6f-e0737588733b;file-id=996117;retry=0</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>user-agent=&quot;fts_url_copy/3.2.34 gfal2/2.10.0 srm-ifce/1.23.1</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>gSOAP/2.7&quot;</span></font></font></font></code></pre><p style="margin-top: 0.1in; margin-bottom: 0.08in">
	<span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	following shows the same information in an FTP session:</span></font></font></font></p>
	<pre><span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>level=INFO ts=2015-06-15T09:13:19.769+0200</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>event=org.dcache.ftp.response</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>session=door:GFTP-prometheus-AAUYiTEsOCg command=&quot;ENC{SITE</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>CLIENTINFO scheme=gsiftp;appname=\&quot;fts_url_copy\&quot;;appver=\&quot;3.2.34</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>(gfal2</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>2.10.0)\&quot;;job-id=bb62f96e-23da-48c1-bd6f-e0737588733b;file-id=996117;retry=0}&quot;</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>reply=&quot;ENC{250 OK}&quot;</span></font></font></font></code></pre><p style="margin-top: 0.1in; margin-bottom: 0.08in">
	<span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	FTP session identifier (</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>door:GFTP-prometheus-AAUYiTEsOCg</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">in
	above example) allows discovery of all commands and corresponding
	responses for this attempt to upload a file.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>The
	inclusion of this information allows correlation of dCache activity
	against FTS activity, which may prove useful when diagnosing
	problems.</span></font></font></font></code></p>
	<h4 class="western">srmGetSpaceTokens results are cached by SRM
	service</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Clients
	such as FTS query the available space tokens prior to every upload.
	This used to cause a query message to be sent to the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	every time, with </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">querying
	its database. Since the list rarely changes, this release introduces
	a short-lived cache for this information.</span></font></font></font></p>
	<h4 class="western"><a name="asynchronousopenforxrootd"></a>Asynchronous
	open for xrootd</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Pool
	selection in dCache is unbounded in that it may trigger staging from
	tape or internal replication of files. Yet many xrootd clients have
	very short timeouts. To avoid that clients time out during staging,
	dCache xrootd doors now use the asynchronous reply format of the
	xrootd protocol. In this format, the server immediately responds to
	an kXR_open request, telling the client that the actual response
	will be provided asynchronously at some point in the future.</span></font></font></font></p>
	<h4 class="western"><a name="supportforcustomhttpresponseheaders"></a>
	Support for custom HTTP response headers</h4>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Support
	has been added to the webdav door and the pool so that custom HTTP
	response headers may be configured. To demonstrate this, the Server
	response header now has the value </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dCache/&lt;version&gt;</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">where
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>&lt;version&gt;</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">is
	the installed dCache version.</span></font></font></font></p>
	<h3 class="western">Other changes</h3>
	<h3 class="western"><a name="increaseprecisionoftiminggauges"></a>Increase
	precision of timing gauges</h3>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	precision of timing gauges used by services like </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">and
	</font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>pnfsmanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">has
	been improved.</span></font></font></font></p>
	<h1 class="western">Databases</h1>
	<h3 class="western">New defaults for database names and owners</h3>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	defaults for database names are now such that each logical database
	is stored separately. Except for Chimera, this means that each RDBMS
	enabled service uses its own database. The default name is that of
	the service, e.g. </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">stores
	its data in a database called </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>srm</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">,
	and the </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">service
	stored its data in a database called </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>spacemanager</font></font></font></code><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">The
	default owner has been changed to </font></font></font><font color="#656974"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><code>dcache</font></font></font></code><font color="#656974">
	</font><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">for
	all databases, including Chimera.</span></font></font></font></p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">New
	common configuration properties control the defaults for all
	databases, but per service overrides are of course possible:</span></font></font></font></p>
	<pre>#<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><code>  </font></code><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>---- Default host of RDBMS used by various services.</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#   Various services need an RDBMS. Each service is recommended to use its</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#   own logical database, but these may or may not be hosted in the same RDBMS</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#   instance. This setting defines the host of the RDBMS used.</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>dcache.db.host = localhost</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#  ---- Default RDBMS user account by various services.</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>dcache.db.user = dcache</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#  ---- Default password of RDBMS used by various services.</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>dcache.db.password =</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#  ---- Default password file for RDBMS used by various services.</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#   Follows the format of the PostgreSQL pgpass file format. Avoids putting</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#   the passwords in the dCache configuration files.</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>#</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>dcache.db.password.file =</span></font></font></font></code></pre><p style="margin-top: 0.1in; margin-bottom: 0.08in">
	<br/>
<br/>

	</p>
	<p style="margin-top: 0.1in; margin-bottom: 0.08in"><span style="display: inline-block; border: none; padding: 0in"><font face="Roboto, Helvetica, sans-serif"><font size="2" style="font-size: 10pt"><font color="#656974">Upon
	upgrade, existing sites should update the settings to match the
	previous setup:</span></font></font></font></p>
	<pre><span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>srm.db.name = dcache</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>srm.db.user = srmdcache</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>spacemanager.db.name = dcache</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>spacemanager.db.user = srmdcache</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>pinmanager.db.name = dcache</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>pinmanager.db.user = srmdcache</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>transfermanagers.db.name = dcachet</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>transfermanagers.db.user = srmdcache</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>replica.db.name = replicas</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>replica.db.user = srmdcache</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>chimera.db.name = chimerac</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>chimera.db.user = chimera</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>billing.db.name = billing</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>billing.db.user = srmdcache</span></font></font></font></code>

<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>alarms.db.name = alarms</span></font></font></font></code>
<span style="display: inline-block; border: none; padding: 0in"><font color="#000000"><font face="Courier New, monospace"><font size="2" style="font-size: 10pt"><code>alarms.db.user = srmdcache</span></font></font></font></code></pre><p style="margin-top: 0.1in; margin-bottom: 0.08in">
	<br/>
<br/>

	</p>
</div>
<p><script src="dCache%202.13%20Release%20Notes_files/jquery.js"></script><script src="dCache%202.13%20Release%20Notes_files/jquery-ui.js"></script><script src="dCache%202.13%20Release%20Notes_files/bootstrap.js"></script><br/>
<br/>

</p>
</body>
</html>