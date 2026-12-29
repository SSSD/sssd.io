SSSD as a systemd userdb (varlink) provider
############################################

Related ticket(s):
------------------
    https://github.com/SSSD/sssd/issues/5104

Problem statement
-----------------
systemd defines a `User/Group Record Lookup API via Varlink
<https://systemd.io/USER_GROUP_API/>`__ ("userdb"). A provider drops an
``AF_UNIX`` ``SOCK_STREAM`` socket into ``/run/systemd/userdb/`` and answers
the ``io.systemd.UserDatabase`` interface (JSON records over varlink). This
API is richer than the glibc NSS ``struct passwd``/``struct group`` interface
and works during early boot and late shutdown where D-Bus is unavailable.

SSSD today exposes identity data only through NSS, D-Bus (InfoPipe) and its
own responders. It has no way to serve records to systemd userdb consumers
(``userdbctl``, ``systemd-homed``, ``systemd-logind``, ``nss-systemd``,
...). This design proposes a first proof-of-concept bridge so SSSD-managed
users and groups are visible through the userdb API.

Use cases
---------
As an administrator who has joined a host to an identity domain via SSSD, I
want ``userdbctl user <name>`` and other systemd userdb consumers to resolve
SSSD-managed users and groups, so that components built on the userdb API can
see domain identities.

As a packager/administrator, I want this capability to be strictly opt-in: it
must not be built, installed-active, or reachable through ``sssd.conf`` unless
I explicitly enable it.

Overview of the solution
------------------------
A new standalone, socket-activated helper (``sssd_userdb``) implements the
``io.systemd.UserDatabase`` varlink interface and answers each query by
looking SSSD data up through SSSD's own NSS module. For this first PoC it
populates only the fields available from the standard NSS interface.

Several approaches were considered:

* **Extend the NSS or IFP responder** — rejected: mixes a second wire protocol
  into an existing daemon and couples userdb availability to that responder.
* **Bridge via the InfoPipe (D-Bus) API** — rejected: adds a hop and
  serialization per lookup, IFP is optional, and D-Bus is unavailable in early
  boot (the very reason userdb uses varlink).
* **A dedicated in-tree responder with direct sysdb access** — the right
  long-term home, but heavier than needed for a PoC.
* **A standalone bridge over SSSD's NSS client (chosen)** — smallest change
  that proves the end-to-end pipeline and reuses all existing cache/backend
  plumbing.

Two further decisions shape the design:

* **Data source.** The bridge calls SSSD's NSS client ``_nss_sss_*`` functions
  directly (linked in statically from the SSSD NSS client sources), rather than
  going through glibc NSS. This avoids a recursion loop (glibc NSS →
  ``nss-systemd`` → the
  userdb multiplexer → this provider → glibc NSS → ...), which systemd does
  *not* guard against for third-party providers, and ensures only SSSD data is
  served.
* **Concurrency.** The ``_nss_sss_*`` calls are synchronous/blocking. To avoid
  head-of-line blocking, the PoC uses **instance-per-connection** socket
  activation (``Accept=yes``): systemd spawns one short-lived instance per
  connection, so a slow backend blocks only that instance. The multiplexer
  queries all providers in parallel for every lookup (including misses for
  records SSSD does not own), so the socket can be hit frequently; if volume
  warrants it, a single long-lived listener that ``fork()``\ s per connection
  (cheaper than exec per connection) is the documented scaling step, and a
  fully asynchronous responder is the step beyond that.

Scope for the PoC: only the standard passwd/group fields; enumeration,
privileged record sections, and SSSD-specific extras (SSH keys, certificates,
account expiry, e-mail) are out of scope.

Implementation details
----------------------
New helper ``sssd_userdb`` (proposed location ``src/sss_client/userdb/``):

* Built with ``sd-varlink`` (``libsystemd`` >= 257) and serves the varlink
  conversation on the connection file descriptor inherited from systemd.
* Builds the SSSD NSS client sources as a static convenience library
  (``libsss_nss_static.la``, no ``-module`` / version script) and links it in,
  so the ``_nss_sss_*`` symbols resolve statically without linking against the
  loadable NSS module. Calls
  ``_nss_sss_getpwnam_r``, ``_nss_sss_getpwuid_r``, ``_nss_sss_getgrnam_r``,
  ``_nss_sss_getgrgid_r`` and ``_nss_sss_initgroups_dyn`` (all exported). Each
  call is wrapped with ``NSS_STATUS_*`` handling, a bounded SSS client timeout,
  and ``ERANGE`` buffer-grow retries.

Methods of ``io.systemd.UserDatabase`` (each request carries ``service``,
which must equal the socket name ``io.sssd`` or ``BadService`` is returned):

* ``GetUserRecord`` (by ``userName`` or ``uid``) → ``getpwnam``/``getpwuid`` →
  record with ``userName``, ``uid``, ``gid``, ``realName``, ``homeDirectory``,
  ``shell``, ``disposition`` and ``service``; ``incomplete`` is ``false``.
* ``GetGroupRecord`` (by ``groupName`` or ``gid``) → ``getgrnam``/``getgrgid``
  → record with ``groupName``, ``gid``, ``members`` and ``service``.
* ``GetMemberships`` (by ``userName`` and/or ``groupName``) →
  ``initgroups_dyn``/``getgr*`` → a stream of ``{userName, groupName}`` pairs
  using the varlink ``more`` flag.

Error mapping: ``NOTFOUND`` → ``io.systemd.UserDatabase.NoRecordFound``;
``UNAVAIL``/``TRYAGAIN`` → ``ServiceNotAvailable``; a request with no lookup key
(an enumeration request) → ``EnumerationNotSupported``. ``disposition`` is
derived from a fixed UID boundary (``system`` vs ``regular``).

Known limitation: ``GetMemberships(groupName=...)`` returns only the explicit
(supplementary) members from ``struct group.gr_mem``; users whose *primary* GID
is the group are not included, because that would require a passwd-side
enumeration matching ``pw_gid`` (out of scope here, and disabled by default in
SSSD via ``enumerate = false``). This is the same gap present in systemd's own
NSS bridge (``nss_group_record_by_name()``) and matches traditional
``getent group`` / ``/etc/group`` semantics; the primary-group edge is still
discoverable through ``GetMemberships(userName=...)``, which does report the
user's primary group.

systemd units (installed, but see "Configuration changes" for default state):

* ``io.sssd.userdb.socket`` — ``ListenStream=/run/systemd/userdb/io.sssd``,
  ``Accept=yes``, ``WantedBy=sockets.target``, ordered ``After=sssd.service``.
  This is the entry the userdb multiplexer discovers.
* ``io.sssd.userdb@.service`` — per-connection template running
  ``sssd_userdb`` on the inherited socket; ordering-only dependency on
  ``sssd.service`` (no ``Wants=``), so it is independent of the SSSD monitor
  lifecycle. If SSSD is not running, lookups return ``ServiceNotAvailable``.

The helper is deliberately **not** an SSSD responder: it has no monitor
service-table entry, no confdb registration, no ``services=`` handling, and
does not use the ``sssd_check_socket_activated_responders`` guard. The only
way to activate it is to enable the systemd socket.

Configuration changes
---------------------
* **Build.** Everything is gated behind a new ``./configure`` switch
  ``--with-userdb-varlink`` (default: off at the ``configure`` level), which
  also performs the ``libsystemd``/``sd-varlink`` checks. Because the feature
  needs ``libsystemd >= 257`` (for the public ``sd-varlink``/``sd-json`` API),
  the RPM spec builds it by default only on distributions that ship it
  (Fedora 42+ / RHEL 10+) and leaves it off elsewhere. The SSSD CI builds (distcheck,
  Coverity and static analysis) pass ``--with-userdb-varlink`` so the code is
  compiled and analysed; the FreeBSD CI build, which has no ``libsystemd``,
  leaves it off.
* **No sssd.conf changes.** The feature cannot be enabled through SSSD
  configuration; there is no new ``sssd.conf`` option or ``services=`` value.
* **Disabled at run time by default.** Being built and installed does not make
  the provider active. No enabling systemd preset is shipped, so on Fedora and
  RHEL (whose baseline preset policy is ``disable *``) the socket stays disabled
  out of the box, exactly like the SSSD responder sockets. An administrator
  activates it explicitly with
  ``systemctl enable --now io.sssd.userdb.socket``.

How To Test
-----------
With an SSSD-enrolled host and the feature built/installed:

#. Enable the socket: ``systemctl enable --now io.sssd.userdb.socket`` and
   confirm the socket appears: ``ls /run/systemd/userdb/``.
#. Resolve an SSSD user through userdb:
   ``userdbctl user <sssd-user>`` and
   ``userdbctl --service=io.sssd user <sssd-user>``.
#. Resolve a group and memberships: ``userdbctl group <sssd-group>``.
#. Low-level call:
   ``varlinkctl call /run/systemd/userdb/io.sssd
   io.systemd.UserDatabase.GetUserRecord '{"userName":"<user>","service":"io.sssd"}'``.
#. Confirm the per-connection instance exits shortly after the query.

