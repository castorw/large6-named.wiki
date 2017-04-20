# Installation
Installation is easy for every user who had a little experience with Python.

## Requirements
* Python 2.6 or later
* Python module **dnslib** (can be obtained by invoking **pip install dnslib**)
* Python module **ipaddress** (can be obtained by invoking **pip install ipaddress**)

## Setup guidelines
1. Install Python2.6+ (depends on your platform)
2. Install **dnslib** and **ipaddress** library
  ```bash
  pip install dnslib ipaddress
  ```
3. Copy the sample configuration to **large6-named.conf**
  ```bash
  cp large6-named.conf.sample large6-named.conf
  ```
4. Edit the configuration to fit your requirements
5. Launch the **large6-named** server from its directory
  ```bash
  python large6-named.py
  ```