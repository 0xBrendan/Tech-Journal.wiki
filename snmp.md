When we installed/enabled SNMP on the linux clients in our environment, we used large pre-written commands containing a plethora of different flags/options. Yet none of what these did or what we were doing was explained to us. To better understand this, I want to look through the man page for the commands and flags used and document a bit of what things meant.

snmpwalk [APPLICATION OPTIONS] [COMMON OPTIONS] [OID]

Command I used in the lab: 
snmpwalk -Os -c applecider -v2c web01-brendan system

-Os : Display the MIB object name (plus any instance or other subidentifiers) 

MIB stands for Management Information Base and is a collection of information organized hierarchically

ex: sysUpTime.0 = Timeticks: (14096763) 1 day, 15:09:27.63


-c : set the community string
In this case we are using applecider

-v2c : specifies the protocol version to use ( 1 | 2c | 3 ) Overrides the defVersion token in the snmp.conf

Object Identifiers: web01-brendan (host) system (system information)

Further reading:
[SNMP, MIB, & OID](https://www.es.paessler.com/info/snmp_mibs_and_oids_an_overview?utm_source=google&utm_medium=cpc&utm_campaign=SWE_EN_DSA_Urls_path:2_&utm_adgroup=/info/snmp_mibs_and_oids_an_overview&utm_adnum=expdsa_en_03&utm_campaignid=1014242114&utm_adgroupid=49780902437&utm_targetid=dsa-381971869151&utm_customerid=205-432-5021&utm_location=1012443&gclid=EAIaIQobChMI59ni4t-p5wIVHMayCh1fSA0gEAAYASAAEgIz6vD_BwE)
[Flags](https://man.cx/snmpcmd)