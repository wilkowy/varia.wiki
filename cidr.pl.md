# cidr.pl

## **CIDR calculator** (_IPv4 only_)

Options:
- `cidr.pl -v <ip>` - validate IP's correctness
- `cidr.pl <ip>` - translates IP to longint and hexadecimal form
- `cidr.pl <int>` - translates longint-IP to IP and hexadecimal form
- `cidr.pl x<hex>` - translates hex-IP to longint and IP form
- `cidr.pl <ip>/<cidr>` - calculates IP-range and netmask
- `cidr.pl <ip>/<mask>` - calculates IP-range and CIDR or best matching IP-range, CIDR and then IP-range
- `cidr.pl <ip1> <ip2>` - calculates CIDR and netmask
- `cidr.pl <ip1>-<ip2>` - _same as above_
- `cidr.pl <ip1> - <ip2>` - _same as above_ 