# large6-named
**large6-named** is a simple network prefix-driven DNS server built specifically for large IPv6 network segments. The IPv6 standard defines use of /64 prefix of its /128 prefix space as a standard solution for implementing basic access segments. This would required creation of **2^64** (18 446 744 073 709 551 616) PTR or AAAA records to cover whole segment with reverse and forward hostnames. Creating a zone files for standard DNS server (eg. BIND) is impossible since it does not (yet) implement any pattern-based name resolution.

## Overview
**large6-named** dynamically responds to DNS requests by matching the request against patterns defined in configuration file. This server can delivery both reverse (PTR) and forward (AAAA) lookups.

### Features
* IPv6 prefixes with variable length supported
* Reverse lookup of internet numbers (PTR queries)
* Forward lookup of internet numbers (AAAA queries)
* Pattern-driven dynamic hostname generation
* Authoritative server with SOA (Start-Of-Authority) and NS (Name-server) records
* Support for special static entries (ie. gateways, servers, etc.), which are omitted from dynamic hostname generation