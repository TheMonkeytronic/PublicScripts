**MAIN JOB DESCRIPTION**
1. Get file from ftp client into /srv/ftp/ftp_secure/incoming
2. Copy file (rsync) from /srv/ftp/ftp_secure/incoming to /srv/nextcloud-transfer (done by nextcloud-transfer)
3. rsync in archive mode to nextcloud folder, however the fuck I do this but do it

**PROCESS DESCRIPTION**

To do so, the following needs to be correct:
ftp_secure has to be made. It's home directory is /srv/ftp/ftp_secure. It doesn't have a home directory.
The folder "incoming" in /srv/ftp/ftp_secure needs to be made.
With sudo netplan, a network configuration needs to be applied, if you wish against a standard dhcp.
The network configuration needs to look like https://github.com/TheMonkeytronic/PublicScripts/netplan1. Please make sure to replace the mac address, have a gateway and a dns server.
vsftpd needs to be installed via apt
vsftpd needs to be configured by updating the configuration in /etc/vsftpd, make sure to edit the file as superuser :=)
rsync needs to be installed via apt
Add the user nextcloud-transfer. It's home directory is /srv/nextcloud-transfer.
Append the group "ftp_secure" to the user nextcloud-transfer.
Change the rights to 750 on /srv/ftp/ftp_secure and do so recursively.
