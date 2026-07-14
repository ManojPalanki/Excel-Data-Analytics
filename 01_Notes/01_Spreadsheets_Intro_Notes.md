# Spreadsheets Introduction

## What is Microsoft Excel?

Microsoft Excel is a spreadsheet application used to store, organize, calculate, analyze, and visualize data.

Excel is widely used by Data Analysts for:

* Data entry and storage
* Data cleaning
* Data analysis
* Calculations
* Reporting
* Creating charts and dashboards

---

## Workbook

A workbook is an Excel file that contains one or more worksheets.

Example:

`Retail_Sales_Analysis.xlsx`

The entire Excel file is called a **workbook**.

A workbook can contain multiple worksheets for different purposes.

Example:

```text
Retail_Sales_Analysis.xlsx
│
├── Raw_Sales_Data
├── Customer_Data
├── Product_Data
├── Analysis
└── Dashboard
```

---

## Worksheet

A worksheet is an individual spreadsheet inside an Excel workbook.

Worksheets are used to store and organize data.

A workbook can contain multiple worksheets.

For example:

* Raw_Sales_Data
* Customer_Data
* Product_Data
* Analysis
* Dashboard

Each of these is a separate worksheet inside the same workbook.

---

## Workbook vs Worksheet

| Workbook                        | Worksheet                                |
| ------------------------------- | ---------------------------------------- |
| Complete Excel file             | Individual spreadsheet inside a workbook |
| Contains one or more worksheets | Contains rows, columns, and cells        |
| Saved as an Excel file          | Exists inside the workbook               |
| Example: `Sales_Analysis.xlsx`  | Example: `Raw_Sales_Data`                |

---

## Rows

Rows run horizontally across an Excel worksheet.

Rows are identified using numbers.

Examples:

```text
1
2
3
4
5
```

Excel has **1,048,576 rows** in a worksheet.

---

## Columns

Columns run vertically across an Excel worksheet.

Columns are identified using letters.

Examples:

```text
A
B
C
D
E
```

After Column Z, Excel continues with:

```text
AA
AB
AC
```

Excel has **16,384 columns**, ending with Column `XFD`.

---

## Cell

A cell is the intersection of a row and a column.

Cells are used to enter and store data.

Example:

```text
A1
```

`A` represents the column.

`1` represents the row.

Therefore, `A1` is the cell located at Column A and Row 1.

---

## Cell Reference

A cell reference is the unique address of a cell.

Examples:

```text
A1
B5
C10
D25
```

Cell references are used to identify specific cells in Excel.

---

## Active Cell

The active cell is the currently selected cell in a worksheet.

Data entered using the keyboard is placed into the active cell.

The active cell is identified by a border around the selected cell.

---

## Sheet Tabs

Sheet tabs are located at the bottom of an Excel workbook.

They are used to navigate between worksheets.

Worksheets can be:

* Created
* Renamed
* Moved
* Copied
* Deleted
* Hidden
* Unhidden
* Assigned tab colors

Meaningful worksheet names should be used instead of default names such as:

```text
Sheet1
Sheet2
Sheet3
```

Better names include:

```text
Raw_Data
Cleaned_Data
Analysis
Dashboard
```

---

## Excel Ribbon

The Ribbon is the command area located at the top of Microsoft Excel.

It organizes Excel commands and features into different tabs and groups.

Common Ribbon tabs include:

* Home
* Insert
* Page Layout
* Formulas
* Data
* Review
* View

---

## Home Tab

The Home tab contains commonly used Excel commands.

It is mainly used for:

* Copy and paste
* Font formatting
* Alignment
* Number formatting
* Cell styles
* Inserting and deleting cells
* Editing

---

## Insert Tab

The Insert tab is used to add objects to a worksheet.

Examples include:

* Tables
* PivotTables
* Pictures
* Shapes
* Charts
* Sparklines

---

## Page Layout Tab

The Page Layout tab is used to control the appearance and printing layout of a worksheet.

It includes options for:

* Themes
* Margins
* Orientation
* Paper size
* Print area
* Scaling

---

## Formulas Tab

The Formulas tab provides tools for working with Excel formulas and functions.

It includes:

* Function Library
* Defined Names
* Formula Auditing
* Calculation Options

---

## Data Tab

The Data tab contains tools used to manage, clean, organize, and analyze data.

Common features include:

* Sort
* Filter
* Data Validation
* Remove Duplicates
* Text to Columns
* Queries and Connections

The Data tab is especially important for Data Analysts.

---

## Review Tab

The Review tab contains tools used for reviewing and protecting Excel workbooks.

It includes:

* Spelling
* Comments
* Notes
* Accessibility
* Worksheet protection
* Workbook protection

---

## View Tab

The View tab controls how worksheets and workbooks are displayed.

It includes:

* Workbook Views
* Show and Hide options
* Zoom
* Freeze Panes
* Window Management

---

## Organizing an Excel Workbook

A well-organized Data Analytics workbook could use the following structure:

```text
Raw_Data
    ↓
Cleaned_Data
    ↓
Analysis
    ↓
Dashboard
```

### Raw_Data

Contains the original dataset.

The raw data should be preserved whenever possible.

### Cleaned_Data

Contains data that has been prepared for analysis.

### Analysis

Contains calculations, summaries, and insights.

### Dashboard

Contains KPIs, charts, and other visualizations used to communicate results.

---

## Importance of Workbook Organization for Data Analysts

Proper workbook organization:

* Makes the workbook easier to understand
* Improves navigation
* Separates raw data from analysis
* Reduces confusion
* Makes reports easier to maintain
* Helps other analysts understand the workbook
* Makes the workbook more professional

---

## Key Takeaways

* Microsoft Excel is a spreadsheet application.
* A workbook is an Excel file.
* A worksheet is an individual spreadsheet inside a workbook.
* Worksheets contain rows, columns, and cells.
* Rows are identified by numbers.
* Columns are identified by letters.
* A cell is the intersection of a row and a column.
* A cell reference identifies the location of a cell.
* The Ribbon organizes Excel commands into tabs and groups.
* Meaningful worksheet names improve workbook organization.
* Data Analysts should keep raw data, analysis, and dashboards logically organized.

