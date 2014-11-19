# Getting Configuration from RADIUS Server

One of the lesser used features of Coova Chilli (ChilliSpot) seems to be the radconfig stuff. This allows you to store settings in the RADIUS database instead of in the config files. You can even change settings while the server is running, and they will be reloaded roughly every hour (I believe). Documentation for this is rather sparse however.

The "refresh" is controlled by the "interval" option. There is no way to set this option in the /etc/chilli/config file as the functions file that processes this into valid config files doesn't have any interval option. You could modify the init script to pass it as a command line option, or edit /etc/chilli.conf. The best solution, since you are already passing back Administrative Session options, is to pass it back as one of those options. Some digging through the code reveals the default interval is set to 1 hour (3600 seconds), you can see below how to pass through an interval of 10 minutes for more frequent config checks.

Firstly, you need an Administrator user in your radcheck tables. For example, we'll use _radmin_ as our admin user with the password _foobar_.

Our radcheck table will look something like the following
<table border="1" cellspacing="0" cellpadding="4">
<tbody>
<tr>
<th scope="col">Username</th>
<th>Attribute</th>
<th>OP</th>
<th>Value</th>
</tr>
<tr>
<td>radmin</td>
<td>Password</td>
<td>:=</td>
<td>foobar</td>
</tr>
<tr>
<td>radmin</td>
<td>Service-Type</td>
<td>==</td>
<td>Administrative-User</td>
</tr>
</tbody>
</table>
Our radreply table can now contain attributes that will configure the hotspot. It might look something like this.
<table border="1" cellspacing="0" cellpadding="4">
<tbody>
<tr>
<th scope="col">Username</th>
<th>Attribute</th>
<th>OP</th>
<th>Value</th>
</tr>
<tr>
<td>radmin</td>
<td>ChilliSpot-Config</td>
<td>+=</td>
<td>macpasswd=apples</td>
</tr>
<tr>
<td>radmin</td>
<td>ChilliSpot-Config</td>
<td>+=</td>
<td>uamallowed=mysite.com</td>
</tr>
<tr>
<td>radmin</td>
<td>ChilliSpot-Config</td>
<td>+=</td>
<td>uamallowed=sistersite.com</td>
</tr>
<tr>
<td>radmin</td>
<td>ChilliSpot-Config</td>
<td>+=</td>
<td>interval=600</td>
</tr>

</tbody>
</table>