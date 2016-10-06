#Description
...a script (when I say "script", I mean a slightly modified API request :) ) to automate the creation of a FIR (Fast Incident Response) incident when a new Snort/Suricata alert fires.

The script can be run via cron job (Ex. every minute) to monitor new (uncategorized) alerts within Security Onion's securityonion_db database for the past `n` minutes.

One can modify the severity of alerts the script monitors by tweaking the priority value in the MySQL select statement.  

#Installation
1. Start with a fully updated and configured server or standalone Security Onion installation, as well as a fully updated and configured FIR installation.<br />
https://github.com/Security-Onion-Solutions/security-onion/wiki/Installation <br />
https://github.com/certsocietegenerale/FIR <br />

2. On the Security Onion installation, install python-mysqldb (this is required for Python to interface w/ MySQL)<br />
`sudo apt-get install python-mysqldb`
<br /><br />
On the Security Onion installation, perform the following:
<br /><br />
If `git` is not installed:
<br />
`sudo apt-get install git`
<br /><br />
then...
<br /><br />
`sudo git clone https://github.com/weslambert/alert2` 
<br /><br />
`cd alert2`<br />
`sudo cp alert2* /usr/bin/`<br />
`sudo chmod +x alert2*`<br />
4. Modify the values in the script to reflect your desired incident creation<br ?>
More information available at https://your-local-fir-server.com/api/<br />
5. Create a cron job to run the script every `x` minutes.<br />
`sudo vi /etc/cron.d/alert2fir`<br />
In the file, put the following:
<br />
`SHELL=/bin/sh`<br />
`PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin`<br />
`* * * * * root /usr/bin/alert2fir.py` 

This will execute the alert2fir script every minute (which, in turn, will search the last minute of uncategorized alerts from securityonion_db and create incidents in FIR for them).

To be continued...