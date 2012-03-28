# Excursions

<table>
<tr>
<th>Method</th>
<th>Path</th>
<th>Purpose</th>
</tr>
<tr>
<td>
GET
</td>
<td>
<tt>/excursions/134-viaje-por-donana</tt>
</td>
<td>
HTML page with the embeded excursion and the ViSH framework (logo, session data, etc.)
</td>
</tr>
<tr>
<td>
GET
</td>
<td>
<tt>/excursions/134-viaje-por-donana.json</tt>
</td>
<td>
JSON with the excursion data (id, name, slides..)
</td>
</tr>
<tr>
<td>
GET
</td>
<td>
<tt>/excursions/134-viaje-por-donana.full</tt>
</td>
<td>
The excursion in fullscreen without the ViSH framework
</td>
</tr>
<tr>
<td>
GET
</td>
<td>
<tt>/slides/30-lince</tt>
</td>
<td>
The HTML of the slide, within the ViSH framework
</td>
</tr>
<tr>
<td>
GET
</td>
<td>
<tt>/slides/30-lince.json</tt>
</td>
<td>
JSON with the slide data (id, title, etc.)
</td>
</tr>
<tr>
<td>
GET
</td>
<td>
<tt>/slides/30,314,20,7,14.json</tt>
</td>
<td>
JSON of a set of transparences, identified by their ID
</td>
</tr>
<tr>
<td>
GET
</td>
<td>
<tt>/search?query=lince&type=slide</tt>
</td>
<td>
Search in ViSH resources. The `query` parameter includes the search string. The `type` parameter filters by content type
</td>
</tr>
</table>