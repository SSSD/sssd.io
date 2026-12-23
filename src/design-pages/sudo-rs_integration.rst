SUDO-RS Integration
###################

Problem Statement
*****************
Starting with version 0.2.14, ``sudo-rs`` is able to read the sudoers rules from
a socket in text format. We need to be able to provide this client with the sudoers
rules, using a mechanism separate from the one used for ``sudo``, which uses
a binary protocol.

Solution Overview
*****************
A new responder, ``sssd_sudoers``, is added. It listens on a UNIX socket called
``sudoers``, placed in the same directory as the other responder sockets
(usually ``/var/lib/sss/pipes/sudoers``). The socket has permissions ``0600``,
and only clients running as root are served.

The protocol is intentionally trivial:

#. The client connects to the socket.
#. The responder sends all the sudo rules present in the cache, formatted as a
   sudoers file.
#. The responder closes the connection.

The responder never contacts the backends and never refreshes rules. The rules
are stored and kept up to date in the cache by the existing periodic tasks of
the sudo provider (full and smart refresh). The rules in the cache are shared
between the ``sudo`` and ``sudoers`` responders.

The lifecycle of ``sssd_sudoers`` is the same as that of the ``sudo``
responder: it is either started by the monitor, when ``sudoers`` is listed in
the ``services`` option, or socket-activated by systemd. In both cases it is
tied to the main ``sssd`` service.

Implementation Details
**********************

Process model
=============
``sssd_sudoers`` is modeled after ``sssd_sudo``:

* It is initialized with ``sss_process_init()``, passing the new socket name
  ``SSS_SUDOERS_SOCKET_NAME``, ``SSS_DFL_UMASK``, the configuration entry
  ``CONFDB_SUDOERS_CONF_ENTRY`` and a new bus name ``SSS_BUS_SUDOERS``.
* It registers itself with the monitor (``sss_monitor_register_service()``)
  and exposes the common responder interface
  (``sss_resp_register_service_iface()``).
* It reads its configuration from the monitor's ``config.ldb``.
* It keeps the domain and subdomain list up to date with
  ``schedule_get_domains_task()``.
* It supports ``--socket-activated`` (``SSSD_RESPONDER_OPTS``) so that, when
  socket-activated, it exits after ``responder_idle_timeout``.
* It only reads the cache. The cache is written only by the backend
  (``sssd_be``), either through its periodic refresh tasks or when
  ``sssd_sudo`` asks it to refresh the rules of a user. ``sssd_sudoers`` sends
  no rule requests to the data provider.
* Because of this, ``sssd_sudoers`` requires a sudo provider to be configured
  in the domain. This is the case by default for the LDAP, IPA and AD
  providers, as ``sudo_provider`` defaults to the value of ``id_provider``.
  The ``sudo`` responder does not need to be enabled.

On SysV systems, no extra init script is needed: the ``sssd`` init script starts
the monitor, and the monitor starts ``sssd_sudoers`` when it is listed in
``services``.

The monitor's list of known services, the sbus service names and
``sssd_check_socket_activated_responders`` are extended with ``sudoers``.

Socket and access control
=========================
* Path: ``SSS_SUDOERS_SOCKET_NAME``, defined in ``Makefile.am`` as
  ``$(pipepath)/sudoers``, next to ``SSS_SUDO_SOCKET_NAME``. Like the ``sudo``
  socket, it is not configurable.
* Permissions: when the responder creates the socket itself, it uses
  ``SSS_DFL_UMASK`` (``0177``), which results in mode ``0600`` and the process
  user as owner. When socket-activated, the systemd unit sets
  ``SocketMode=0600`` and ``SocketUser=@SSSD_USER@``.
* As a second layer of protection, the connection setup function rejects any
  peer whose effective UID is not ``0``. Root can connect despite the socket
  permissions, while the responder's own user, although allowed by the
  permissions, is rejected by this check. In practice, only root clients are
  served.
* The process must run as ``@SSSD_USER@`` (or root) because it needs to read
  the cache files.

Connection handling
===================
The common ``accept_fd_handler()`` always registers the client file descriptor
for ``TEVENT_FD_READ`` after the connection setup function returns. Once the
receiving side has been shut down with ``shutdown(SHUT_RD)``, the socket is
immediately readable (EOF), so this first read event is used to trigger the
reply. No change to the common responder code is needed.

``sss_client_fd_handler()`` keeps the client and responder idle timers
working, so a client that never reads is disconnected after
``client_idle_timeout``.

The text is generated for every connection, before anything is sent, with
one cache search per domain, so each connection receives a consistent snapshot
of the cache at the time it connected.

Error handling
==============
The reply is all-or-nothing. If anything fails while the rules are being
generated, the output produced so far is discarded and the reply consists only
of the header and a comment describing the error. The error is also logged.

.. code-block:: text

    # Generated by SSSD (sssd_sudoers).
    # SSSD ERROR: unable to read sudo rules from domain 'ldap.test' [5]: Input/output error

The fixed ``# SSSD ERROR:`` prefix allows tools to recognize the situation.

A partial rule set is never sent, because a sudoers file without some of its
rules is not necessarily more restrictive than the complete one. It can grant
more than intended:

* In a sudoers file, the last matching rule wins, and rules are often used to
  restrict what an earlier rule allows. For example, with these two rules:

  .. code-block:: text

      alice ALL = (root) ALL
      alice ALL = (root) !/usr/bin/bash

  if the second rule is lost, ``alice`` can run ``bash`` as root.
* The ``Defaults`` lines can enforce restrictions such as ``use_pty``,
  ``requiretty`` or I/O logging. Losing them silently weakens the policy.
* ``sudo-rs`` ignores comments, so a trailing error comment does not prevent
  it from applying the partial rules. The client has no way of knowing that
  the result is incomplete.

With the all-or-nothing approach, ``sudo-rs`` reads the error reply as a valid
sudoers file without rules, so failures deny access instead of granting it.
The price is that, while the error persists, users cannot use the rules
provided by SSSD. This is preferable to granting unintended privileges, and
it is usually temporary, as the next request generates the rules again.

If the error happens while sending (``EPIPE``, client gone), nothing more can
be sent: the error is logged and the connection is closed.

An empty cache is not an error: the reply contains the header and a
``# SSSD: no sudo rules in cache`` comment.

Reading the rules from the cache
================================
For each top-level domain with a sudo provider, all the rules are read with
``sysdb_search_custom()`` using the filter ``(objectClass=sudoRule)`` under
``SUDORULE_SUBDIR``. Rules for subdomains are stored in the parent domain
tree, as the ``sudo`` responder already assumes.

The rules are served regardless of their expiration timestamp. The ``sudoers``
responder does not trigger the on-demand refresh that the ``sudo`` responder
performs for expired rules; it relies on the periodic full and smart refresh
tasks of the provider. These tasks depend only on the domain's sudo provider,
not on the ``sudo`` responder being enabled.

Rules whose ``sudoNotBefore``/``sudoNotAfter`` window does not include the
current time are filtered out at generation time with
``sysdb_sudo_filter_rules_by_time()``. As the rules are generated again for
every connection, the result stays accurate without needing time-based syntax
in the output.

The code shared with the ``sudo`` responder (``sudo_order_cmp()``,
``sort_sudo_rules()``, ``sudosrv_query_cache()`` and ``sudosrv_format_runas()``)
is moved from ``src/responder/sudo/sudosrv_get_sudorules.c`` to a new
``src/responder/common/sudo_rules_common.c`` and renamed with an ``sss_sudo_``
prefix.

Conversion to sudoers format
============================
This is the core of the new responder. The output looks like this:

.. code-block:: text

    # Generated by SSSD (sssd_sudoers).
    Defaults <options of the cn=defaults rules>
    # rule: <cn> (domain <domain>, sudoOrder <n>)
    <users> <hosts> = (<runas users> : <runas groups>) <TAGS:> <commands>
    ...

Ordering
--------
In LDAP, when several rules match, the one with the highest ``sudoOrder`` wins.
In a sudoers file, the last matching rule wins. Rules from all domains are
therefore sorted in ascending ``sudoOrder``, with ties broken by domain order
and then by ``cn``. The ``sudo_inverse_order`` option of the ``[sudoers]``
section reverses the order, as it does for the ``sudo`` responder. The
``Defaults`` lines generated from the ``cn=defaults`` rules come first.

Attribute mapping
-----------------
.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Attribute
     - sudoers output
   * - ``sudoUser``
     - User list: ``name``, ``%group``, ``#uid``, ``%#gid``, ``+netgroup``,
       ``ALL`` and ``!`` negation. User and group names are converted to their
       output form (see below).
   * - ``sudoHost``
     - Host list, copied as is.
   * - ``sudoRunAsUser`` / ``sudoRunAs``
     - First part of the runas specification ``(users : groups)``, with names
       converted to their output form.
   * - ``sudoRunAsGroup``
     - Second part of the runas specification ``( : groups)``.
   * - No runas attribute
     - No runas specification, which defaults to root in both LDAP and
       sudoers.
   * - ``sudoCommand``
     - Command list, keeping ``!``, ``ALL``, digest prefixes and arguments.
   * - ``sudoOption``
     - Options with an exact equivalent become tags or command options:
       ``!authenticate`` → ``NOPASSWD:``, ``authenticate`` → ``PASSWD:``,
       ``noexec`` → ``NOEXEC:``, ``setenv`` → ``SETENV:``,
       ``log_input``/``log_output`` → ``LOG_INPUT:``/``LOG_OUTPUT:``,
       ``role=``/``type=`` → ``ROLE=``/``TYPE=``, ``runcwd=`` → ``CWD=``,
       ``runchroot=`` → ``CHROOT=``, ``command_timeout=`` → ``TIMEOUT=``.
       Other options are handled as inexact conversions (see below).
   * - ``sudoNotBefore`` / ``sudoNotAfter``
     - Not written; used to filter the rules at generation time.

Name qualification
------------------
The ``sudo`` responder avoids ambiguous names by adding ``sudoUser: #uid`` for
the single user it is asked about. This is not possible when all the rules are
sent. User and group names in ``sudoUser``, ``sudoRunAsUser``,
``sudoRunAs`` and ``sudoRunAsGroup`` are therefore written exactly as NSS
returns them to the client, using ``sss_output_fqname()`` with the settings of
the rule's domain: fully qualified when the domain uses fully qualified names.
Otherwise, a rule for ``alice`` would not match the NSS name ``alice@domain``.

Escaping
--------
A helper escapes or quotes the sudoers special characters (``\ , : = ( ) " #
!`` and spaces) according to the field type, so that a value such as ``a,b`` or
``x:y`` cannot create or merge entries. A value containing a newline or another
control character cannot be escaped safely, because it could inject a new line
into the output. Such a value is handled like an inexact conversion (see below):
it is removed from the rule, and a comment explaining the modification shows
the original value, with the control characters written as escape sequences
(``\n``, ``\t``, etc.). If the removed value is negated (``!``), the whole rule is
written as a comment instead, because removing a negation would grant more
than intended.

Inexact conversions
-------------------
Some ``sudoOption`` values have no tag or command-option equivalent (for
example ``env_keep+=…``, ``!requiretty`` or ``timestamp_timeout=…``). In LDAP,
they apply only when the rule matches, which sudoers cannot express. Each of
them is converted into a ``Defaults:<rule users>`` line placed just before the
rule, preceded by a comment explaining how the rule was modified:

.. code-block:: text

    # rule: webadmins (domain ldap.test, sudoOrder 10)
    # SSSD: sudoOption 'env_keep+=SSH_AUTH_SOCK' cannot be limited to this rule.
    # SSSD: converted to 'Defaults:%webadmins@ldap.test'; it now applies to every
    # SSSD: sudo command these users run on any host, not only the commands below.
    Defaults:%webadmins@ldap.test env_keep+="SSH_AUTH_SOCK"
    %webadmins@ldap.test ALL = (root) NOPASSWD: /usr/bin/systemctl

* ``<rule users>`` is the full ``sudoUser`` list of the rule, with the same
  name conversion and escaping as the rule line.
* If ``sudoUser`` contains ``ALL``, a global ``Defaults`` line is written and
  the comment states that the option now applies to all users.
* Several inexact options of the same rule share a single ``Defaults:`` line
  and a single comment block listing all of them.
* Values are quoted and escaped (``env_keep+="A B"``).
* If two rules set opposite values of the same option for the same users, the
  value applied last by the client wins. This is documented in the man page.
* Each conversion is also logged at ``SSSDBG_MINOR_FAILURE`` level with the
  rule ``cn`` and domain.

Syntax not supported by sudo-rs
-------------------------------
``sudo-rs`` supports most of the sudoers syntax, but not all of it. In
particular, some wildcards are not accepted. ``sssd_sudoers`` ignores this
limitation, because handling it would make the responder specific to
``sudo-rs``, and we want it to be generic.

If an unsupported feature is used, ``sudo-rs`` behaves as it would with a local
``sudoers`` file: it reports an error and acts accordingly. It will be up to the administrators
to **avoid using** these features if they want to use ``sudo-rs``, just as they
would with a local ``sudoers`` file.

Configuration
=============
* A new ``[sudoers]`` section accepts ``debug_level``,
  ``responder_idle_timeout``, ``client_idle_timeout``, ``sudo_inverse_order``
  and the usual responder options.
* ``sudoers`` becomes a valid value for the ``services`` option.
* New constant ``CONFDB_SUDOERS_CONF_ENTRY`` (``config/sudoers``).
* ``src/config/cfg_rules.ini``, SSSDConfig and ``sssd.conf(5)`` are updated.
* ``sssd_check_socket_activated_responders`` refuses socket activation when
  ``sudoers`` is also listed in ``services``, as it does for ``sudo``.

systemd units
=============
``sssd-sudoers.socket.in``, modeled after ``sssd-sudo.socket.in``:

.. code-block:: ini

    [Unit]
    Description=SSSD sudoers responder socket
    Documentation=man:sssd.conf(5) man:sssd-sudoers(5)
    After=sssd.service
    BindsTo=sssd.service
    DefaultDependencies=no
    Conflicts=shutdown.target

    [Socket]
    ExecStartPre=@libexecdir@/sssd/sssd_check_socket_activated_responders -r sudoers
    ListenStream=@pipepath@/sudoers
    SocketUser=@SSSD_USER@
    SocketGroup=@SSSD_USER@
    SocketMode=0600

    [Install]
    WantedBy=sssd.service

``sssd-sudoers.service.in``, modeled after ``sssd-sudo.service.in``:

.. code-block:: ini

    [Unit]
    Description=SSSD sudoers responder
    Documentation=man:sssd.conf(5) man:sssd-sudoers(5)
    After=sssd.service
    BindsTo=sssd.service
    RefuseManualStart=true

    [Install]
    Also=sssd-sudoers.socket

    [Service]
    Environment=DEBUG_LOGGER=--logger=files
    EnvironmentFile=-@environment_file@
    ExecStart=@libexecdir@/sssd/sssd_sudoers ${DEBUG_LOGGER} --socket-activated
    CapabilityBoundingSet=
    Restart=on-failure
    User=@SSSD_USER@
    Group=@SSSD_USER@
    @supplementary_groups@

How To Debug
************
* The responder logs to ``sssd_sudoers.log``.
* Every inexact conversion is logged at ``SSSDBG_MINOR_FAILURE`` level
  with the rule name and domain, and is also visible as a comment in
  the output.
* The output can be inspected as root with, for example,
  ``socat - UNIX-CONNECT:/var/lib/sss/pipes/sudoers``.

Documentation
*************
The documentation and man pages need to be updated with information about this
responder. In particular, they must explain how the rules are converted to text
and how errors, escaping and inexact conversions are handled. Debugging methods
also need to be documented to enable administrators to verify the results.

Future Work
***********
A huge number of sudoers rules can exist in enterprise environments. This could
introduce some delays both in producing the rules (``sssd_sudoers``) and in
processing them (``sudo-rs``). If this happens, we can discuss filtering the
rules by user with the ``sudo-rs`` developers. Because they clearly
stated they want to keep this protocol as simple as possible, we will pursue
this improvement **only** if we observe these delays.

On the SSSD side, the cost of producing the rules can be reduced, without
changing the protocol, by caching the generated text. The rules do not change
very frequently and the same text is returned to all clients, so
``sssd_sudoers`` could keep it in memory and return it to new clients instead
of generating it for every connection. The cached text would have to be
discarded when:

* A backend writes sudo rules to the cache (full refresh, smart refresh or a
  per-user refresh requested by ``sssd_sudo``). The backend would notify
  ``sssd_sudoers`` through a new sbus method (for example
  ``sssd.sudoers.Rules.Invalidate``), called right after the cache transaction
  is committed in ``sdap_sudo_refresh_done()`` and ``ipa_sudo_refresh_done()``.
* The domain or subdomain list changes.
* The next ``sudoNotBefore`` or ``sudoNotAfter`` boundary of any cached rule
  is reached, using a timer scheduled when the text is generated.

An error reply must never be cached. This improvement will only be considered
if generating the rules for every connection proves to be too slow.

Authors
*******
* Alejandro López <allopez@redhat.com>
* Claude Code (Opus 5.5 Medium)
