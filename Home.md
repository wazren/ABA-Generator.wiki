Welcome to the ABA-Generator wiki!

ABA FILE FORMAT
What does an ABA file look like?

Each line in an ABA file is a "record". An ABA file has three main records, the "descriptive" record, a "detail" record for each transaction and the "file total record" at the end. The first character position of each new record indicates what type of record it is. An ABA record is exactly 120 characters long (excluding new line characters).

<h4>Descriptive record (type 0)</h4>
<table class="descr" border="1" cellpadding="5" cellspacing="0">
		<tbody>
			<tr>
				<td width="60">Char Pos</td>
				<td width="60">Field Size</td>
				<td width="160"><strong>Field Description</strong></td>
				<td align="left"><strong>Specification</strong></td>
			</tr>
			<tr>
				<td>1</td>
				<td>1</td>
				<td>Record Type 0</td>
				<td>Must be '0'</td>
			</tr>
			<tr>
				<td>2-18</td>
				<td>17</td>
				<td>Blank</td>
				<td>Must be filled.</td>
			</tr>
			<tr>
				<td>19-20</td>
				<td>2</td>
				<td>Reel Sequence Number</td>
				<td>Must be numeric commencing at 01. <br> Right justified. Zero filled.</td>
			</tr>
			<tr>
				<td>21-23</td>
				<td>3</td>
				<td>Name of User's Financial Institution</td>
				<td>Must be approved Financial Institution abbreviation. Bank of Queensland's abbreviation is BQL, Westpac's abbreviation is "WBC". Consult your Bank for correct abbreviation.</td>
			</tr>
			<tr>
				<td>24-30</td>
				<td>7</td>
				<td>Blank</td>
				<td>Must be blank filled.</td>
			</tr>
			<tr>
				<td>31-56</td>
				<td>26</td>
				<td>Name of Use supplying file</td>
				<td>Must be User Preferred Specification as advised by User's FI. Left justified, blank filled. All coded character set valid. Must not be all blanks.</td>
			</tr>
			<tr>
				<td>57-62</td>
				<td>6</td>
				<td>Name of Use supplying file</td>
				<td>Must be User Identification Number which is allocated by APCA. Must be numeric, right justified, zero filled.</td>
			</tr>
			<tr>
				<td>63-74</td>
				<td>12</td>
				<td>Description of entries on file e.g. "PAYROLL"</td>
				<td>All coded character set valid. Must not be all blanks. Left justified, blank filled.</td>
			</tr>
			<tr>
				<td>75-80</td>
				<td>6</td>
				<td>Date to be processed (i,e. the date transactions are released to all Financial Institutions)</td>
				<td>Must be numeric in the formal of DDMMYY. Must be a valid date. Zero filled.</td>
			</tr>
			<tr>
				<td>81-120</td>
				<td>40</td>
				<td>Blank</td>
				<td>Must be blank filled.</td>
			</tr>
			<tr>
				<td colspan="4">Note: all unused fields must be blank filled</td>
			</tr>
		</tbody>
	</table>

