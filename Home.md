# Cigarette and Wine Shop Management System
##Development Background
With the development of information technology, a lot of industries have achieved informational management, such as the restaurant ordering meals, shopping and so on. However, for small individual businesses, their daily sales to achieve a very low level of informationization, even if the market for small businesses manage software, but the software multi-purpose, general purpose, the purpose is to make a wider range of users. Due to the lack of specialization, it is difficult to meet the requirements of different users, they are very inconvenient to use. One of my relatives opened a small cigarette and wine shop named Hua Ming, through several times I observed that she is using the notes to record the daily sales, purchase and other information, every few days to account, statistics, efficiency is very low! In order to improve the efficiency of the daily sales management, I intend to develop a special cigarette and wine shop management System.
##System Goals
The design will achieve a small cigarette and wine shop management system to achieve information management. It involved in the daily sales of the entire process, including basic information entry, storage, sales, returns, statistical inquiries and so on. Will be easy to use, improve the efficiency of daily sales management.

Requirements Analysis

Commodity Management:

Product information input, modify the product information, purchase storage, loss of goods records

Sales Management:

Sales information input, return Commodity

Information Inquiry:

Commodity information query, sales inventory inquiries, loss of goods inquiries, sales inquiries

Sale Statistics:

Annual sales statistics, monthly sales statistics, daily sales statistics

Accounts Management:

Accounting records, account inquiries

Employee management:

Employee management

System Design
##Database design( and ER diagrams)

Entity

The user entity

Attributes: username, password, name, private flag.

Commodity entity

Attributes: id, name, number, price, cost, type, standard, small unit, big unit.

The ER diagram is:

Accounts entity

Attributes: account presentation, return flag, recording time, money. 

Relationships
	User and commodity have the relationship of sale and record.
	User and accounts have the management relationship.
	Commodity and type have the belong relationship. 
When designed the logic structure of database, it can be done that create tables in MySQL database using SQL (Structure Query Language).
I created 7 tables in database named tb_user, tb_commodity, tb_sale, tb_saledetails, tb_type, tb_detroy, tb_accounts, and established various constraints between tables and tables based on the ER diagrams above.

##Implementation and Debug

Technology
The realization of the system, using the current very popular browser server model (BS), easy to deploy and use, so no professional computer skills of ordinary people can quickly learn to use.

It is developed on top of the Windows + Apache + MySQL + PHP Web Application Platform (WAMP).

Front-end

HTML + CSS + JavaScript (They are the basis of the web technology)

JQuery

UI framework: JQuery-EasyUI

Chart statistics: JavaScript plugin named Highcharts

Back-end

Use the PHP language.

Data transmission 

Use the Ajax asynchronous transfer JSON data

Development Tools

Since the system is small, I did not use the IDE (Integrated Development Environment), using the Sublime Text 3 editor to edit and Chrome browser developer tools debugging.

##Performance

This is just a small management system specifically for small shops to use. It does not require particularly high performance, just in order to improve the management efficiency and cost of small shops. So I think my management system can deal with the daily sale problems of small shops.

##Closing Remarks

The present era is the information era. For small and medium enterprises, the use of information management system can improve the efficiency of enterprises and enhance their competitiveness. In China, the level of information management of small enterprises (or individual businesses) is still very low, there are many ways to catch up.

