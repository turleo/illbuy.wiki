# ID description

Identifiers used here is modification of [xid](https://github.com/rs/xid), but it is 8 bytes instead of 12.


<table border="1">
<caption>id layout</caption>
<tr>
<td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
</tr>
<tr>
<td colspan="4">time</td><td colspan="1">node</td><td colspan="1">pid</td><td colspan="2">counter</td>
</tr>
</table>

- 4-byte value representing the seconds since 1st of Jan, 2025
- 1-byte machine identifier
- 1-byte process id (second byte of erlang pid)
- 2-byte counter, starting with a random value.

