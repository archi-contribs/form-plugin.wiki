Every graphical object can be export into an Excel spreadsheet.

For simple object, just provide the following properties (case insensitive):
* **excelSheet** [string]: the name of the tab in the Excel file
* **excelCell** [string]: reference of the cell in the Excel sheet. It can be any specified in any syntax allowed by Excel like "D9" or "$D$9" or any cell name recorded in the sheet.
* **excelCellType** [string]: type of Excel cell. Must be one of:
  - **string** (the default)
  - **boolean**
  - **numeric**
  - **formula**
* **excelDefault** [string]: specifies what to do if the value to export to Excell is null (case of a property that has not been created for example). Must be one of:
   - **blank**: the cell will be blanked
   - **zero**: the cell will contain a 0 in numeric cells, an empty string in string and formula cells and false in boolean cells

For tables, the following properties must be provided in the "table" section:
* **excelSheet** [string]: the name of the tab in the Excel file
* **excelFirstLine** [integer]: number of the first Excel line where the table lines must be inserted
and the following property must be provided in the "column" sections:
* **excelColumn** [string]: reference of the Excel column.
* **excelCellType** [string]: type of Excel cell. Must be one of:
  - **string** (the default)
  - **boolean**
  - **numeric**
  - **formula**
* **excelDefault** [string]: specifies what to do if the value to export to Excell is null (case of a property that has not been created for example). Must be one of:
   - **blank**: the cell will be blanked
   - **zero**: the cell will contain a 0 in numeric cells, an empty string in string and formula cells and false in boolean cells

If an Excel property is declared in any graphical object, then the "export to Excel" button will be shown up. Else, the button will be hidden.