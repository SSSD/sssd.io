SSSD 2.13.3 Release Notes
=========================

Highlights
----------

New features
~~~~~~~~~~~~

- SSSD responders now support smartcard PIN entry on an external keypad. When a
  smartcard reader has a built-in PIN pad, the PAM conversation can delegate PIN
  collection to the hardware instead of prompting the user via the application.

Important fixes
~~~~~~~~~~~~~~~

- `CVE-2026-127101 <https://nvd.nist.gov/vuln/detail/cve-2026-127101>`_ - NULL dereference before protocol version negotiation in PAM/sudo (CVSS 5.5)
- `CVE-2026-127099 <https://nvd.nist.gov/vuln/detail/cve-2026-127099>`_ - Stack buffer overflow via unchecked BN_bn2bin in SSH
  certificate key extraction (CVSS 5.9)
- `CVE-2026-146567 <https://nvd.nist.gov/vuln/detail/cve-2026-146567>`_ - IdP group name collision allows privilege escalation (CVSS 7.8)
- `CVE-2026-127100 <https://nvd.nist.gov/vuln/detail/cve-2026-127100>`_ - NULL dereference via malformed JSON oauth2_code in PAM (CVSS 5.5)
- `CVE-2026-149758 <https://nvd.nist.gov/vuln/detail/cve-2026-149758>`_ - NSS netgroup memory leak on failed setnetgrent (CVSS 3.3)
- `CVE-2026-146566 <https://nvd.nist.gov/vuln/detail/cve-2026-146566>`_ - PAM v1 zero-length auth token not properly cleared (CVSS 5.5)
- `CVE-2026-149757 <https://nvd.nist.gov/vuln/detail/cve-2026-149757>`_ - PAM zero-length string not properly handled (CVSS 5.5)
- IdP provider initgroups results are now treated as authoritative, so revoked
  group members are correctly removed from the cache.

Configuration changes
~~~~~~~~~~~~~~~~~~~~~

- Default ``use_fully_qualified_names`` to true for ``id_provider=idp``.
- A login-shell from a dedicated user override, either local or centrally
  managed by IPA, will have a higher precedence than the override_shell option.

Tickets Fixed
-------------

* `#7529 <https://github.com/SSSD/sssd/issues/7529>`__ - sss_override does not take precedence over override_shell directive
* `#8979 <https://github.com/SSSD/sssd/issues/8979>`__ - Keycloak Group Sync does not remove Groups
* `#9117 <https://github.com/SSSD/sssd/issues/9117>`__ - IdP Entra ID: group membership refresh aborts and silently fails to remove a revoked member when other still-valid members already exist in cache
* `#9425 <https://github.com/SSSD/sssd/issues/9425>`__ - "Please insert smart card" string not translatable
* `#9533 <https://github.com/SSSD/sssd/issues/9533>`__ - PAM authentication fails after krb5_child expires due to stale child process reference
* `#9746 <https://github.com/SSSD/sssd/issues/9746>`__ - passkey: clients reply with the constant state instead of the one received, breaks login against FreeIPA 4.13.6 and later

Detailed Changelog
------------------

.. code-block:: release-notes-shortlog

    $ git shortlog --pretty=format:"%h  %s" -w0,4 2.13.2..2.13.3

    Abhinay Reddy Peddireddy (1):
        5b76619c6  PAM: make smart card insertion prompts translatable
    
    Akshay Sakure (2):
        1912e1aaa  Man: Correct typos, grammer in sssd.conf.5.xml
        f229c97d7  nss: prefer shell overrides over override_shell option
    
    Alejandro López (1):
        60abe6448  UTIL: Fix CVE-2026-127099
    
    Alexey Tikhonov (9):
        ccaeb53a7  CI: require ACCEPTED to be set
        2600034e1  CI: require backport label to be set
        04f6595ec  packit config: add f-45 to the list of targets
        23c67f36e  PTASK: add sanity guards
        daf7d7501  nss: fix leak of netgrent hash entry on failed setnetgrent
        44245369d  sss_child_terminate(): sanity guard fixed
        a993cef6d  idp: Skip malformed objects instead of failing membership sync
        3f4031888  idp: Don't fail group lookup after a group is deleted
        8a9a45aa6  idp: Factor out JSON-array-to-fqname-list helper
    
    Dan Lavu (6):
        8fd053518  tests: add AD forest short-name resolution cases
        40daca957  tests: remove AD range retrieval multihost suite
        2127717b6  tests: remove multihost/alltests/test_default_debug_level.py (IDM-7666)
        89862d2df  tests: remove multihost/alltests/test_journald.py (IDM-7667)
        bd8aea0b1  tests: drop leftover multihost/ad automount fixtures (IDM-7792)
        8153bd94c  tests: drop leftover multihost/alltests automount fixtures (IDM-7800)
    
    Ian Pilcher (1):
        71a8e9b7d  KRB5: Recover when client sends stale krb5_child PID
    
    Jakub Vávra (2):
        9c1e47ab3  tests: add AD LDAP TLS 1.3 connectivity coverage for StartTLS and LDAPS
        f1854038a  Tests: Drop sst_idm_sssd from headers
    
    Joan Torres Lopez (2):
        84d627b48  Responder: support smartcard PIN entry on an external keypad
        07b544b5e  tests: cover smartcard keypad PIN entry in pamsrv_json
    
    Josjuar Lister (1):
        2aa7f7753  passkey: accept the legacy reply state in the KDC plugin
    
    Kaushik Banerjee (5):
        2667472fe  tests: expand krb5_ccachedir and krb5_ccname_template coverage
        d42e33ee6  tests: skip home ccache tests under SELinux enforcing
        59ff4034d  tests: point to the provisioned keytab directly
        3af9b92e7  tests: add krb5_rcache_dir system tests
        963b8b1a2  tests: check ldap_krb5_ticket_lifetime against the obtained credentials
    
    Madhuri Upadhye (9):
        961e080dd  tests: fix false positive journal check for ldap_sudo_search_base warning
        e0d88f256  tests: apply journal stdout check to sudo_provider=none case
        e7dc6ca9b  fix(test): run DS LDAP setup and ops on the SUT for mrack
        12748adac  ci: do not override requirements.txt framework pins in PRCI
        842f9ec02  tests: create host keytab via kadmin.local on the KDC
        618c5ede3  tests: populate cache before expire assertions in cache_testing
        b17f26741  tests: allow wall-clock slack in KCM client idle timeout check
        416361e9c  tests: remove multihost/ad/test_automount.py
        6ad84452b  p11_child: fix mode name in usage error messages
    
    Pavel Březina (11):
        69b27f31e  tests: list_core_files is no longer available
        c650c65d7  pam: set empty password when authtok_lenght is zero in v1
        2c939d81c  pam: use talloc_free(preq->cctx)
        a667ec234  confdb: default to fully qualified names for IdP
        5e9fe5704  pam: reject requests before version negotiation
        6b8e3bbfc  sudo: reject requests before version negotiation
        1cead6b52  ssh: define an explicit protocol version
        652afca7b  autofs: terminate the protocol version table
        85e625e08  ifp: correct the protocol version table name
        76b9070b4  sss_client: validate version reply length
        d3b8afc8c  responder: require valid protocol version in SSS_GET_VERSION
    
    Peter Fern (1):
        f6deaff8c  idp: Implement initgroups sync
    
    Peter Šišan (5):
        ef413e745  tests: fix test_ldap__user_cannot_login_when_no_remaining_grace_logins
        a938e7c05  tests: use expiration() instead of ldap.modify()
        54ed72302  tests: add `test_ipa__hbac_supplementary_group_allows_login_with_auto_private_groups`
        5114874ad  tests: add `test_ipa__hbac_rule_is_applied_until_ipa_hbac_refresh_interval`
        6ea1ded1e  tests: remove `test_hbac.py` tests
    
    Rakesh Kumar (1):
        6ffb40c41  util: Fix core_dumpable fallback logic and add man page docs
    
    Scott Poore (3):
        758d011b3  Tests: Add idp login tests for keycloak and entraid
        93cbea9b5  tests: add example idp-credentials file
        4b1118e91  Tests: oidc_child tests need to add api scope
    
    Tomas Halman (2):
        c0601bd4b  pam: handle invalid oauth2_code values in JSON responses.
        e0522c888  man: Security consideration for ldap_sudo_search_base
    
    krishnavema (9):
        1a767371e  tests: add krb5 .k5login and cache timestamp regression tests
        2d7d941b0  tests: remove legacy krb5 multihost suite migrated to system tests
        6226caffe  CONFLICT! tests: migrate multihost/alltests automount tests to system tests
        a4b02551a  tests: resolve automount backport conflict
        c8e6f8ac5  tests: migrate multihost/alltests/test_default_debug_level.py
        0bbaabb35  tests: migrate krb_access_provider .k5login cases to system tests
        76560e9b8  tests: address krb5 access provider review comments
        311a08efc  tests: migrate automount-from-bash coverage to system tests
        207b7362b  tests: remove multihost automount-from-bash tests
    
    sents (1):
        06e9b35d4  Use name instead def_name when handling ldap uuid
    
    sssd-bot (2):
        26a6d26d4  pot: update pot files
        529180e62  Release sssd-2.13.3
    
    zhaoshuang (4):
        965bdf389  pam: guard against zero-length string items in extract_string
        d2953b0e0  idmap: harden sss_idmap_bin_sid_to_dom_sid against malformed binary SIDs
        7eca6fcf7  tests: add malformed binary SID test cases for sss_idmap_bin_sid_to_dom_sid
        386bba5ff  KCM: deep-copy cred_blob in kcm_cred_dup to avoid use-after-free

