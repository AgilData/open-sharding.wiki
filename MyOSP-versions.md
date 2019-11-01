<p>&nbsp;</p>

<p>&nbsp;</p>

<table>
	<tbody>
		<tr>
			<td><a href="/wiki/show/open-sharding/MyOSP">MyOSP</a> Version</td>
			<td>Notes</td>
		</tr>
		<tr>
			<td>1.1</td>
			<td>legacy version - do not use</td>
		</tr>
		<tr>
			<td>1.2</td>
			<td>myosp1.2 branch currently broken, use osp-virtual-hosts instead</td>
		</tr>
		<tr>
			<td>1.3</td>
			<td>thread-safe, optimized, streaming results (protocol changes since 1.2)</td>
		</tr>
		<tr>
			<td>1.4</td>
			<td>New protocol with version control, version 1 (10 byte header)</td>
		</tr>
		<tr>
			<td>1.5&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;</td>
			<td>New protocol version 2 (includes 4 byte sequence number in header, header now 14 bytes)</td>
		</tr>
	</tbody>
</table>
&nbsp;

<p>&nbsp;</p>

<div><a href="/wiki/show/open-sharding/MyOSP">MyOSP</a> 1.2 Change Log</div>

<div>&nbsp;</div>

<div>1.2.018 - Populates server_capabilities flag in MYSQL structure with CLIENT_TRANSACTION bit when connecting to an OSP process. This fixes an issue with Python/Django where the framework was not disabling autocommit</div>

<div>&nbsp;</div>
