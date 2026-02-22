Useful commands and files to check:
<table>
<tr>
	<td>hostname</td>
	<td><code>hostname</code>, <code>hostnamectl</code>, <code>/etc/hostname</code>, <code>/etc/hosts</code></td>
</tr>
<tr>
	<td>system information</td>
	<td><code>uname -a</code>; <code>uptime -s</code>, <code>who -b</code> (uptime)</td>
</tr>
<tr>
	<td>logged users</td>
	<td><code>users</code>, <code>who</code></td>
</tr>
<tr>
	<td>AppArmor</td>
	<td><code>aa-status</code>, <code>systemctl is-enabled apparmor</code></td>
</tr>
<tr>
	<td>ufw</td>
	<td><code>ufw status</code></td>
</tr>
<tr>
	<td>ssh</td>
	<td><code>systemctl status sshd</code>, <code>ss -tlnp</code>, <code>sshd -t</code>, <code>/etc/ssh/sshd_config</code></td>
</tr>
<tr>
	<td>memory</td>
	<td><code>free</code>, <code>/proc/meminfo</code></td>
</tr>
<tr>
	<td>disk</td>
	<td><code>df</code> (usage), <code>lsblk</code> (partitioning)</td>
</tr>
<tr>
	<td>processor</td>
	<td><code>top</code>, <code>vmstat</code>, <code>/proc/cpuinfo</code></td>
</tr>
<tr>
	<td>cron</td>
	<td><code>crontab -e</code>, <code>/etc/crontab</code></td>
</tr>
<tr>
	<td>network</td>
	<td><code>ip address</code>, <code>ip route</code>, <code>/sys/class/net/[interface name]/address</code></td>
</tr>
<tr>
	<td>sudo</td>
	<td><code>visudo</code>, <code>visudo -c</code>, <code>/etc/sudoers</code></td>
</tr>
<tr>
	<td>password policies</td>
	<td><code>/etc/login.defs</code>, <code>chage -l</code> (password timers); <code>/etc/pam.d/common-password</code>, <code>/etc/security/pwquality.conf</code> (password quality)</td>
</tr>
<tr>
	<td>users</td>
	<td><code>adduser</code> / <code>useradd</code>; <code>deluser</code> / <code>userdel</code>; <code>usermod</code> / <code>gpasswd</code>; <code>/etc/passwd</code>, <code>/etc/shadow</code>, <code>getent passwd</code>; <code>groups</code></td>
</tr>
<tr>
	<td>groups</td>
	<td><code>addgroup</code> / <code>groupadd</code>; <code>delgroup</code> / <code>groupdel</code>; <code>getent group</code>, <code>/etc/group</code></td>
</tr>
</table>
