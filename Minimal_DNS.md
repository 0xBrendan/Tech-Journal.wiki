When we spun up the minimal windows server install, instead of managing DNS entries directly through the commandline, we instead opted to do so through the GUI via proxy (mgmt-server). This is likely the faster and more familiar solution for our use case, but given no server GUI in any instance, how would manage DNS entries?

Once the DNS server role has been enabled, it seems that the command "dnscmd" can be used in the following format for creating DNS entries: 

dnscmd ServerName /RecordAdd ZoneName ComputerName TTL A IPAddress /f

ex: 

dnscmd.exe dnshost.mydomain.mycompany.com /RecordAdd mydomain.mycompany.com prodcs 10 A 100.10.15.52

