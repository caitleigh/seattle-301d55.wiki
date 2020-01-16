# SQL
Structured Query Language
## What is SQL?
A language designed to allow both technical and non-technical user query, manipulate, and transform data from a relational database. 

## Relational databases
A relational database represents a collection of related(two-dimensional) table (tables are similar to an excel spreadsheet). Includes rows and columns.

## Lessons
_### _SELECT queries__
To select specific columns 
SELECT column, another_column,... FROM mytable;

To select all columns 
SELECT * FROM mytable;


_To select query with constraints_
SELECT column, another_column, …
FROM mytable
WHERE condition
    AND/OR another_condition
    AND/OR …;

### Filtering 
_Select query with unique results_
SELECT DISTINCT column, another_column, …
FROM mytable
WHERE condition(s);

_Select query with ordered results_
SELECT column, another_column, …
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC;

_Select query with limited rows_
SELECT column, another_column, …
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC

FROM LECTURE 
https://docs.google.com/presentation/d/1BgQ3lzkMI-HqNnlNPjy4E3NeMYnl5qwqrqoWtu6AJCU/edit#slide=id.g63707e3fc7_0_16

