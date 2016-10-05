#Description
...a script to automate the running of a GRR (Google Rapid Reponse) flow when a new Snort/Suricata alert fires.

The script can be run via cron job (Ex. every minute) to monitor new (uncategorized) alerts within Security Onion's securityonion_db database for the past `n` minutes.

One can modify the severity of alerts the script monitors by tweaking the priority value in the MySQL select statement.  

#Installation
1. Start with a fully updated and configured server or standalone Security Onion installation.<br />
https://github.com/Security-Onion-Solutions/security-onion/wiki/Installation <br />
2. Install python-mysqldb (this is required for Python to interface w/ MySQL)<br />
`sudo apt-get install python-mysqldb`
<br />
3. Create password file for your GRR credentials (username on first line, password on second line). 
4. To be continued...