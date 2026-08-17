# SQL Learning Journey
This repository contains my SQL practice and learning progress to become a Data Analyst.

## Goals
- Document my journey of learning SQL and other tools to become a Data Analyst.
- Share my learning process in a way that is clear and easy to follow.
- Help others who want to follow in my footsteps.
- Demonstrate the skills I acquire along the way.

## Projects


## Structures 


## SQL-Challenges

### Lesson-01-SELECT
A SELECT statement is a digital search request used to look up and display specific information from a database without changing or deleting anything. Think of it like using search filters on a shopping website to show only the exact items you want to see.



  ## 1. Business Challenge 1 Marketing Campaign
Department: Marketing

### Problem:
Marketing wants to send a promotional email to every customer. The email should start with the customer's first name and will be sent to their email address. 

### My analysis:
Marketing needs the customer's first name to personalize the email and the email address to send the campaign.


### SQL Solution

SELECT first_name, email
FROM customer;


### Expected Result
The query returns the first name and email address of every customer. This information can be used by the Marketing department to send promotional emails.

---

## 2. Business Challenge 2 Customer Service
Department: Service desk

### Problem:
A customer calls customer service. The agent wants to verify the customer's identity before discussing the account. 

### My analysis:
I need the customer data. The “customers” table contains the customers’ IDs, as well as their first and last names.

### SQL Solution

SELECT first_name, last_name, customer_id 
FROM customer; 

### Expected Result
The query returns each customer's first name, last name, and customer ID. This information helps the customer service agent verify the customer's identity before discussing the account.


## Reflection
Today I learned that before writing SQL I should understand what the business really needs. Only then should I choose the table and the columns.

---

###  Lesson-02-SELECT DISTINCT 
Use DISTINCT only when duplicate values are not useful for the business question. DISTINCT compares the selected columns, not just one column.

## 1. The CEO's Question 

### Problem: The CEO asks: How many different movie ratings do we currently have in our catalog?

### My analysis:
They want to know the different movie ratings available in the catalog. 

### SQL Solution

SELECT DISTINCT(rating) 
FROM film; 

## Expected Result
The CEO wants to know the different movie ratings available in the catalog. He is not interested in how many movies there are. He only wants to know the available ratings.

### Lesson-03-COUNT
COUNT() is used to count rows or values in a database. It is useful when the business question asks "How many?"

## 1. The manager asks: How many customers are in the database?

### My analysis:
In this case, the manager is asking for the total number of customers in the database, so it means we need a number. 

### SQL Solution

SELECT COUNT(*)
FROM customer;

## Expected Result
The query returns the total number of customers registered in the database.

## 2. The CEO asks: How many different movie ratings exist? 

### My analysis:
The business is asking for a number, but only for unique ratings. Therefore, I need to combine COUNT() with DISTINCT.

### SQL Solution

SELECT count (distinct (rating)) 
from film; 

## Expected Result
The query returns the number of different movie ratings available in the catalog.

## Key Takeaways

- COUNT() is useful when the business asks "How many?"
- DISTINCT is useful when we need unique values.
- COUNT(DISTINCT column) tells us how many unique values exist.
- Before writing SQL, I should understand exactly what the business is asking.

## Reflection
Before learning COUNT(), I mainly focused on selecting and displaying information. With COUNT(), I learned how SQL can answer questions that require a number rather than a list of records.


## Topics
- SELECT STATEMENTS
- WHERE
- JOINs
- GROUP BY
- Subqueries
- Etc.

## Tools
- PostgreSQL
- pgAdmin
- GitHub
