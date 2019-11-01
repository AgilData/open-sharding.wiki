<p>This page defines the wire protocol used by OSP.</p>

<p>&nbsp;</p>

<h3>OSP Protocol Version 2</h3>

<p>&nbsp;</p>

<ul>
	<li>1 byte - protocol [1 = Google Protocol Buffer]</li>
	<li>1 byte - protocol_version (2)</li>
	<li>8 byte long integer - message sequence number</li>
	<li>1 byte - final request/response?</li>
	<li>1 byte - reserved for future use</li>
	<li>2 byte integer - message type ID</li>
	<li>4 byte integer - message length</li>
	<li>message bytes (encoded according to the Google Protocol Buffer specification)</li>
</ul>

<div><em>Total header length: 18 bytes</em></div>

<p>&nbsp;</p>

<h3>OSP Protocol Version 1</h3>

<p>This version is used by myosp 1.4.</p>

<p>&nbsp;</p>

<ul>
	<li>1 byte - protocol [1 = Google Protocol Buffer]</li>
	<li>1 byte - protocol_version (1)</li>
	<li>1 byte - final request/response?</li>
	<li>1 byte - reserved for future use</li>
	<li>2 byte integer - message type ID</li>
	<li>4 byte integer - message length</li>
	<li>message bytes (encoded according to the Google Protocol Buffer specification)</li>
</ul>

<div><em>Total header length: 10 bytes</em></div>

<div>&nbsp;</div>

<div>&nbsp;</div>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

