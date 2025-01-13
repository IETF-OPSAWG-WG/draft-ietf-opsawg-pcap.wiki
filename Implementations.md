This wiki tracks known implementations of pcapng. 

### Applications

Application | Language | Read | Write | Default | Comment
--- | --- | --- | --- | --- | ---
[Wireshark](http://www.wireshark.org) | C | Yes | Yes | Yes (since 1.8) | Also includes tshark, mergecap, reordercap, editcap, capinfos
[NetworkMiner](http://sourceforge.net/projects/networkminer/) | .NET | Yes | ? | ? | --
[Tracewrangler](http://www.tracewrangler.com/) | Delphi | Yes | Yes | Yes | File size for reading files is limited to 2GB at the moment
[CommView](http://www.tamos.com/products/commview/) and [CommView for WiFi](http://www.tamos.com/products/commwifi/) | ? | Yes | Yes | No | --
[CloudShark](https://appliance.cloudshark.org) | -- | Yes | Yes | Yes | Exports as pcapng
[pcapfix](https://f00l.de/pcapfix/) | C | Yes | Yes | Yes | writes pcapng when input file is pcapng; otherwise pcapng can be forced with a parameter
[Corelatus GTH](https://github.com/matthiasl/Corelatus-GTH-example-code) | C, Erlang | No | Yes | Yes | --
[NetworkMiner](http://www.netresec.com/?page=NetworkMiner) | Unknown | Yes | Unknown | Unknown | --
[CapLoader](http://www.netresec.com/?page=CapLoader) | MS .NET | Yes | Yes | Unknown | --
[pcapng.com](http://pcapng.com) | N/A | Yes | N/A | Yes | A web page to convert pcapng to pcap (no more since Nov 2022)
[thongs](https://github.com/M-a-z/thongs) | C | No | Yes | Yes | --
[tcpdump](http://www.tcpdump.org) | C | Yes | No | No | Uses libpcap to read pcapng, so support depends on libpcap support; currently, the libpcap API doesn't include explicit pcapng support, so only pcapng files in which all interfaces have the same link-layer type and snapshot length can be read, and all information that doesn't fit in a pcap file is discarded
[Apple's tcpdump](https://opensource.apple.com/source/tcpdump/) | C | Yes | Yes | No | Apple's variant of tcpdump, using their variant of libpcap, which includes APSL-licensed code, and provides (undocumented and unsupported) pcapng APIs, which tcpdump uses, so it's more capable than standard tcpdump with standard libpcap
[tcpreplay](http://tcpreplay.appneta.com) | C | Yes | No | No | Uses libpcap to read pcapng, so support depends on libpcap support
[pktdump](https://launchpad.net/pktdump) | Perl | Yes | No | --
[scapy](https://github.com/secdev/scapy) | Python3 | Yes | No | Yes | --
[OmniPeek](https://www.savvius.com/products/network_monitoring/omnipeek_family) | Unknown | Yes | Yes | Unknown | --
[hcxdumptool](https://github.com/ZerBea/hcxdumptool) | C | No | Yes | Yes (since 4.2.0) | penetration testing tool
[hcxpcapngtool](https://github.com/ZerBea/hcxtools) | C | Yes | No | Yes (since 6.0.0) | conversion to formats hashcat and JtR understand

### Libraries

Library | Language | License | Read | Write | Comment
--- | --- | --- | --- | --- | ---
[libpcap](http://www.tcpdump.org) | C | BSD | Yes (Partial) | No [(Work in Progress)](http://www.mail-archive.com/tcpdump-workers@lists.tcpdump.org/msg07467.html)  | Programs such as tcpdump using libpcap can thus read pcapng
[Apple's libpcap](https://opensource.apple.com/source/libpcap/) | C | BSD/APSL | Yes | Yes | Apple's variant of libpcap; their changes are under the APSL license
[ntar](https://www.winpcap.org/ntar/) | C | BSD | Yes | Yes | --
[python-pcapng](https://github.com/rshk/python-pcapng) | Python | Apache | Yes | Yes (since [96ff792](https://github.com/rshk/python-pcapng/commit/96ff792b09d0ba117b8fd41ed082359f35bf7785)) | --
[awalsh128](https://github.com/awalsh128/PcapngFile/) | C# | BSD | Yes | No | --
[kornholi](https://github.com/kornholi/pcapng) | Rust | MIT | Yes | No | --
[richo](https://github.com/richo/pcapng-rs) | Rust | MIT | Yes | No | --
[akinaru](https://github.com/akinaru/pcapng-decoder-java) | Java | MIT | Yes | No | --
[ryrychj](https://github.com/ryrychj/PcapngUtils) | C# | MIT | Yes | Yes | --
[PcapPlusPlus](https://github.com/seladb/PcapPlusPlus) | C++ | Unlicense | Yes | Yes | --
[LightPcapNg](https://github.com/rvelea/LightPcapNg) | C | MIT | Yes | Yes | --
[java-pcap](https://github.com/SiliconLabs/java_pcap_file_utilities) | Java | Apache 2.0 | Yes | Yes | Silicon Labs pcap and pcapng java library for their Network Analyzer.
[PackageSwiftPcapng](https://github.com/darrellroot/PackageSwiftPcapng) | Swift | MIT | Yes | No | Swift library to parse PCAP and PCAPNG files