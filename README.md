# Medical-Appointment-No-Shows
Using Excel filters to find and handle missing values, then remove duplicates via **Data → Remove Duplicates**. Standardize text (e.g., gender), format dates as `dd-mm-yyyy`, clean column headers, and ensure correct data types (e.g., age as int, date as datetime). 

**1. Identify and Handle Missing Values**
Use Excel's Filter (via Data → Filter) to find blanks in columns. Filter each column and check for empty cells, then decide whether to fill, replace, or delete the rows.

**2. Remove Duplicate Rows**
Go to Data → Remove Duplicates, select the relevant columns, and Excel will delete exact duplicate rows while keeping the first instance.

**3. Standardize Text Values (e.g., Gender, Country)**
Use Find & Replace or formulas like =UPPER() or =PROPER() to correct inconsistent entries (e.g., change “f” and “Female” to a standard “Female”).
Note: Sorting applied to **Appointment ID** column in (lower to [upper)](url)

**4. Convert Date Formats to dd-mm-yyyy**
Select date columns → Right-click → Format Cells → Custom → type dd-mm-yyyy to ensure all dates are in a consistent readable format.

**5. Clean and Rename Column Headers**
Rename headers by removing spaces, using lowercase, and underscores for clarity (e.g., Scheduled Day → scheduled_day).

**6. Check and Fix Data Types**
Format columns appropriately: set date columns as Date, age columns as Number, and large IDs as Text to avoid rounding errors.
