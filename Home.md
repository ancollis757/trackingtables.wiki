Welcome to the trackingtables wiki!

# Instructions (table agnostic)

0. Create a new branch for the latest update, specifying which table is being updated e.g. "December 2022 update - TimeTrack." Remaining instructions as below followed on this branch.

1. Copy data from source, be that archived table or newly recorded data into Scratch_Formatter.

1a. Make changes to the column headings as necessary to exactly match that into the relevant Uploader.

1b.1 Replace all "Null" or "NOT TRACKED" or similar to empty.

1b.2 Select all columns of data except LogDate. Use CTRL + G -> Special -> Blanks to select all blank cells. Click in the formula bar and type NULL. Then hit CTRL + ENTER.

1c.1 Remove carriage returns from "Notes". Select the notes column. Ctrl + H then enter Ctrl + J in the Find What field. Replace with a space.

1c.2 Locate all single speech marks in Notes column and remove.

1d.1 Change date format to YYYY-MM-DD.

1d.2 Copy then paste the dates into Notepad ++ or similar.

1d.3 Copy from Notepad++ into the date column of relevant Uploader. The Date column must be of "TEXT" format. Otherwise the date will be changed to a number that SQL won't recognise as a date.

1d.4 [IF NECKINJ] Look up the current PeriodName from the table; do a SELECT * on [Tracking].[dbo].[NeckInj_wPeriod] and see period for latest entry. Or, create a new period if relevant. Paste into top row and pull down for all rows.

2. Copy all other data into relevant Uploader.

3. Drag down the formulae in any light blue cells until the end of the data (or delete rows below the data if necessary for those columns to be empty below the data.

4. Select last column and copy.

5. Paste into SQL Server query window (on correct database) and remove the starting and ending speech marks.

6. Delete the starting speech mark, the speech mark after "VALUES" and the final comma.

7. Hit F5 to run the query.

8. Delete all data from NeckInj_Uploader and Scratch_Formatter. This is to avoid pushing data to GH.

9. Run relevant FillGapsinTimeSeries.sql for table to fill in any gaps in the time series. Edit the day count therein as needed. BROKEN: WAS WORKING; NOT ISN'T. BUILD A NEW SOLUTION THAT DOES THIS IN PYTHON AND RE-UPLOADS TABLE.

10. Push all changes in case fixes made to relevant Uploader and to capture last gap filling date range.

11. Merge back into master, fixing conflicts as needed.

# Data Creation Guidance

Carriage returns should be avoided in the "Notes" column. Either bespoke code or manual deletion is required to enter into SQL.


