
<table>
	<thead>
		<tr>
			<th>Symbol</th>
			<th>Name</th>
			<th>Meaning</th>
			<th>Availability</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>$f$</td>
			<td>Candidate Function</td>
			<td>Any arbitrary function inside your hypothesis class (e.g., any specific line).</td>
			<td>Available</td>
		</tr>
		<tr>
			<td>$\hat{f}_n$</td>
			<td><strong>The Learned Function</strong></td>
			<td>The specific function your algorithm picked because it minimized error on the $ n $ training samples.</td>
			<td><strong>Available</strong> (This is your model)</td>
		</tr>
		<tr>
			<td>$f^*$</td>
			<td>Best-in-Class Function</td>
			<td>The theoretical best possible function inside your chosen class (ignoring noise).</td>
			<td>Unknown (Theoretical)</td>
		</tr>
		<tr>
			<td>$f_{\text{Bayes}}$</td>
			<td>Bayes Optimal Predictor</td>
			<td>The absolute truth of the universe. Not limited by your model choice.</td>
			<td>Unknown (Theoretical)</td>
		</tr>
	</tbody>
</table>