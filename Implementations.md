This wiki tracks known implementations of pcapng. 

Implementation | Language | Read | Write | Default | Comment
--- | --- | --- | --- | --- | ---
[Wireshark](http://www.wireshark.org) | C | Yes | Yes | Yes (since 1.8) | --
[libpcap](http://www.tcpdump.org) | C | Yes | No [(Work in Progress)](http://www.mail-archive.com/tcpdump-workers@lists.tcpdump.org/msg07467.html)  | No | Programs such as tcpdump using libpcap can thus read pcap-ng
[NetworkMiner](http://sourceforge.net/projects/networkminer/) | .NET | Yes | ? | ? | --
[Tracewrangler] (http://www.tracewrangler.com/) | Delphi | Yes | Yes | Yes | File size for reading files is limited to 2GB at the moment
[CommView](http://www.tamos.com/products/commview/) and [CommView for WiFi](http://www.tamos.com/products/commwifi/) | ? | Yes | Yes | No | --
[CloudShark](https://appliance.cloudshark.org) | -- | Yes | Yes | Yes | Exports as pcapng
[pcapfix](https://f00l.de/pcapfix/) | C | Yes | Yes | Yes | writes PCAPng when input file is PCAPng; otherwise PCAPng can be forced with a parameter