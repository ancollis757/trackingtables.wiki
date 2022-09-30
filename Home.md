Welcome to the trackingtables wiki!

# Instructions

IF IMPORTING LEGACY DATA, FOLLOW ALL STEPS.

IF IMPORTING NEWLY RECORDED DATA ONLY, TYPE DATA DIRECTLY INTO tab NeckInj_Uploader then skip to step 3.

1. Copy data from source into Scratch_Formatter.

1a. Make changes to the column headings as necessary to exactly match that in NeckInj_Uploader.

1b.1 Replace all "Null" or "NOT TRACKED" or similar to empty.

1b.2 Select all columns of data except LogDate. Use CTRL + G -> Special -> Blanks to select all blank cells. Click in the formula bar and type NULL. Then hit CTRL + ENTER.

1c.1 Remove carriage returns from "Notes". Select the notes column. Ctrl + H then enter Ctrl + J in the Find What field. Replace with a space.

1c.2 Locate all single speech marks in Notes column and remove.

1d.1 Change date format to YYYY-MM-DD.

1d.2 Copy then paste the dates into Notepad ++ or similar.

1d.3 Copy from Notepad++ into the date column of NeckInj_Uploader. The Date column must be of "TEXT" format. Otherwise the date will be changed to a number that SQL won't recognise as a date.

2. Copy all other data into NeckInj_Uploader.

3. Drag down the formula in J2 and K2 down until the end of the data.

4. Log up the current PeriodName from the table; do a SELECT * on [Tracking].[dbo].[NeckInj_wPeriod] and see period for latest entry. Or, create a new period if relevant.

5. Select column K and copy.

6. Paste into SQL Server query window (on correct database) and remove the starting and ending speech marks.

7. Delete the starting speech mark, the speech mark after "VALUES" and the final comma.

8. Hit F5 to run the query.

9. Ensure to delete all data from NeckInj_Uploader and Scratch_Formatter before committing and changes to the NeckInj_Uploader template.

# Data Creation Guidance

Carriage returns should be avoided in the "Notes" column. Either bespoke code or manual deletion is required to enter into SQL.

