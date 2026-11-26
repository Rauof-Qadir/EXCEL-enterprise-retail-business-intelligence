# Data Quality Assessment

## Dataset
- Total Records: 5,000
- Total Columns: 15

## Quality Checks
- Missing Values: 0
- Exact Duplicate Rows: 0
- Invalid Quantity: 0
- Invalid Unit Price: 0
- Invalid Unit Cost: 0
- Invalid Discount: 0
- Negative Shipping Cost: 0

## Cleaning Strategy
- Text standardization
- Whitespace removal
- Spelling validation
- Consistent capitalization
- Business rule validation

## Data Integrity
Original raw data is preserved.
All cleaning operations are performed
on a separate Power Query working query.



## Power Query Pipeline

### Query Architecture
- q_RawTransactions: Original source query
- q_CleanTransactions: Transformation query

### Output
- Worksheet: 15_Clean_Data
- Excel Table: tbl_CleanTransactions
- Total Records: 5,000
- Total Columns: 15

### Quality Results
- Missing Values: 0
- Exact Duplicate Rows: 0
- Invalid Numeric Values: 0
- Invalid Discounts: 0
- Negative Shipping Costs: 0

### Data Integrity
Raw data is preserved separately.
Cleaned data is maintained in a separate table.
Power Query Refresh All is used to execute
the saved transformation pipeline.


