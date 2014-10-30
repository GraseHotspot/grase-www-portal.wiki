The Grase Hotspot installs the Squid 3 proxy server for a number of the reasons. One of the purposes is to log what sites a user visits, which can be seen as part of the session information. Another purposes, if desired, is to cache content to reduce overall bandwidth usage. By default, caching is disabled.

## Modifying Squid 3 settings
To modify the Squid 3 settings, you can add config files to the /etc/squid3/grase.conf.d/ directory. Any files in here will be read by the squid config file. This include is done during the ACLs section of the main squid config file, allowing you to create ACLs that block or allow, as ACLs are processed in the order they appear.

# squidGuard

An example config file for using squidGuard

### /etc/squid3/grase.d/sguard.conf
    url_rewrite_program /usr/bin/squidGuard -c /etc/squidguard/squidGuard.conf
    url_rewrite_children 2

Then configure squidGuard as you normally would.

# Dansguardian

Dansguardian is a little harder to setup. Basically, you do a normal Dansguardian setup, but then need to modify the iptables rules.
