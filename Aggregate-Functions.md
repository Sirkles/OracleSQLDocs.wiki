# SQL Aggregate Functions
|<a href='#avg'> AVG </a> | <a href='#count'> COUNT </a> | <a href='#first'> FIRST </a> | <a href='#last'> LAST</a> | <a href='#max'> MAX </a> | <a href='#min'> MIN </a> | <a href='#sum'> SUM </a> |
|:---|:---|:---|:---|:---|:---|:---|

SQL aggregate functions return a single value, calculated from values in a column.

These functions ignore NULL values.

For these examples, they will be using the INVENTORY table defined below.

| NAME | QUANTITY | PRICE | PRODUCT_ID |
|------|----------|-------|----|
| Box of Crackers | 100 | 1.25 | 5841976320 |
| Bottled Water | 50 | 0.75 | 2704831956 |
| Headphones | 75 | 10.00 | 3671580924 | 
| Cellular Smart Phone | 100 | 500.00 | 6103495827 |
| Brand New Video Game | 500 | 60.00 | NULL |
| Monster® Energy Drink | 25 | 2.00 | 8429071365 |
| Baseball | 100 | 2.00 | 1587432096 |
| Mountain Dew® Voltage™ | 50 | 1.25 | 1305764928 |
| Cheddar Cheese | 25 | 1.00 | 4631078925 |
| Cheddar Cheese | 10 | 5.55 | 7023615849 |
| Box of Dozen Donuts | 30 | 4.99 | 9283740651 |

## AVG() <a name=avg></a>
### EXAMPLES
***

## COUNT() <a name=count></a>
* Returns the number of items in a column.

Syntax:
```
COUNT(COLUMN_NAME)
```
### EXAMPLES
```
SELECT COUNT(PRODUCT_ID)
FROM INVENTORY;
```

Output:

| COUNT(PRODUCT_ID) |
|-------------------|
| 10 |
***

## FIRST() <a name=first></a>
### EXAMPLES
***

## LAST() <a name=last></a>
### EXAMPLES
***

## MAX() <a name=max></a>
### EXAMPLES
***

## MIN() <a name=min></a>
* Returns the minimum value of the set of data.

Syntax:
```
MIN(COLUMN_NAME)
```
### EXAMPLES
```
SELECT NAME, PRICE
FROM INVENTORY
WHERE
PRICE = (SELECT MIN(PRICE) FROM INVENTORY)
```
Outputs:

| NAME | PRICE |
|------|-------|
| Bottled Water | 0.75 |
***

## SUM() <a name=sum></a>
* Returns the sum of all of the values in the passed-in column.

Syntax:
```
SUM(COLUMN_NAME)
```
### EXAMPLES
```
SELECT SUM(PRICE)
FROM INVENTORY;
```
Outputs:

| SUM(PRICE) |
|------------|
| 588.79 |
***
