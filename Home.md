Welcome to the trackingtables wiki!

# Instructions

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/nicko/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/nicko/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{background:white;
	mso-pattern:black none;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



1. Copy   data from source into Scratch_Formatter.
--
1a. Make changes to the column   headings as necessary to exactly match that in NeckInj_Uploader.
1b.1 Replace all   "Null" or "NOT TRACKED" or similar to empty.
1b.2 Select all columns of   data except LogDate. Use CTRL + G -> Special -> Blanks to select all   blank cells. Click in the formula bar and type NULL. Then hit CTRL + ENTER.
1c. Remove carriage returns   from "Notes". Select the notes column. Ctrl + H then enter Ctrl + J   in the Find What field. Replace with a space.
1d.1 Change date format to   YYYY-MM-DD.
1d.2 Copy then paste the dates   into Notepad ++ or similar.
1d.3 Copy from Notepad++ into   the date column of NeckInj_Uploader. The Date column must be of   "TEXT" format. Otherwise the date will be changed to a number that   SQL won't recognise as a date.
2. Copy all other data into   NeckInj_Uploader.
3. Drag down the formula in K2   down until the end of the data and note the final row number.
4. Select column K and copy.
5. Paste into SQL Server query   window (on correct database) and remove the starting and ending speech marks.
6. Delete the starting speech   mark, the speech mark after "VALUES" and the final comma.
7. Hit F5 to run the query.



</body>

</html>

