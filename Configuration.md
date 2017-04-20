# Configuration
Example configuration file can be found at <https://github.com/castorw/large6-named/blob/master/large6-named.conf.sample>. It is necessary to create a copy of this file with removed _.sample_ postfix. Therefore file named _large6-named.conf_ needs to be placed within the same directory the _large6-named.py_ is launched from.

Configuration is in structured JSON format.

## Global Directives
* **Configuration**
 * **ServerHostname** - _DNS representation of this name server_
 * **ServerAddress** - _IPv4 address for the server to listen on_
 * **ServerPort** - _UDP port for domain service to listen on_
* **Prefixes** - _section containing prefixes configuration_

## Prefix Directives
Dictionary **Prefixes** from global directives section may contain one or more prefix configuration in the following format.

* **< IPV6_CIDR >** - _IPv6 Classless inter-domain routing notation of prefix (eg. fe80:aaaa:bbbb:cccc::/64)_
 * **Version** - _IP version (4/6)_
 * **ReverseZoneEnabled** - _reverse zone will be active if set to true_
 * **ForwardZoneEnabled** - _forward zone will be active if set to true_
 * **ForwardZoneName** - _forward zone name (eg. ipv6.example.com)_
 * **RecordPattern** - _pattern for creating hostnames from addresses (uses substitutions listed below)_
 * **RecordTTL** - _DNS TTL for records sent out from server_
 * **StartOfAuthority** - _DNS SOA record for forward and reverse zone_
    * **PrimaryNameServer** - _primary DNS server responsible for zone_
    * **AdminContact** - _DNS SOA administrative contact for the zone_
    * **SerialNumber** - _current serial number of zone (change when updating prefix/zone configuration)_
    * **RefreshTime** - _zone refresh time_
    * **RetryTime** - _zone fail retry time_
    * **ExpireTime** - _zone expiration time_
    * **MinimumTTL** - _zone minimum TTL_
 * **NameServers** - _list of name servers authoritative for the zone_
 * **StaticEntries** - _list of static entries (described below)_

### Record Pattern Substitutions
You can use several substitutions which will represent the internet numbers in your hostnames.
* **%f** - _full exploded IP protocol address_
* **%r** - _remain of address after prefix (host address without prefix)_

#### Examples
RecordPattern set to **%f.ipv6.example.com** for prefix **fe80:1b:12ff:09a::/64** would resolve IPv6 address **fe80:1b:12ff:09a:bcd:1a:445:fa** to **fe80001b12ff09a0bcd001a044500fa.ipv6.example.com**.

RecordPattern set to **%r.ipv6.example.com** for prefix **fe80:1b:12ff:09a::/64** would resolve IPv6 address **fe80:1b:12ff:09a:bcd:1a:445:fa** to **0bcd001a044500fa.ipv6.example.com**.

### Static Entries
Static entries allow you to specify unique hostnames for specific address within prefix for both reverse (PTR) and forward (AAAA) lookup.
Basic configuration per entry is simple: **"fc00:bccd:efff:ffff::1": "gateway.ipv6.example.com"**

Advanced configuration may contain the following entries:
* **< IPV6_ADDR >** - _internet protocol address for which this static entry exists_
  * **Hostname** - _target hostname_
  * **ForwardLookup** - _if set to true forward lookup will be enabled for this entry (default: true)_
  * **ReverseLookup** - _if set to true reverse lookup will be enabled for this entry (default: true)_
  * **RecordTTL** - _specify different TTL for this record (by default follows global setting)_

#### Examples
Simple configuration:
```json
"StaticEntries": {
    "fc00:bccd:efff:ffff::1": "gateway.ipv6.example.com",
    "fc00:bccd:efff:ffff::ff0f": "giraffe.ipv6.example.com"
}
```

Advanced configuration:
```json
"StaticEntries": {
    "fc00:bccd:efff:ffff::1": {
        "Hostname": "gateway.ipv6.example.com",
        "ForwardLookup": false
    },
    "fc00:bccd:efff:ffff::ff0f": {
        "Hostname": "giraffe.ipv6.example.com",
        "ForwardLookup": true,
        "ReverseLookup": true,
        "RecordTTL": 1800
    }
}
```