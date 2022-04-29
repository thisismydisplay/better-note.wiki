# Entity Relationship Diagram

![solo-evernote-clone](https://user-images.githubusercontent.com/66559149/166075676-002611c3-cb44-4067-8c16-250d78796df9.png)


## users
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>userName</td>
<td>string</td>
<td>not null, unique</td>
</tr>
<tr>
<td>email</td>
<td>string</td>
<td>not null, unique</td>
</tr>
<tr>
<td>hashedPassword</td>
<td>string.binary</td>
<td>not null, unique</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

## notebooks
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<td>title</td>
<td>varchar</td>
<td>not null</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

## notes
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<td>notebookId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<td>title</td>
<td>varchar</td>
<td></td>
</tr>
<tr>
<td>content</td>
<td>text</td>
<td>not null</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

## tags
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>tagName</td>
<td>varchar</td>
<td>not null</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

## noteTag

<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>noteId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<td>tagId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

