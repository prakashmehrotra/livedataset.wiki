# Supported Data Types

Power BI API supports limited data types viz. 
* Integer (Int64)
* Double (double)
* Boolean (bool)
* DateTime (DateTime)
* String (string)

However, SQL or other data sources provides many more types. In order to have better data aggregation in Power BI, other non-supported data types has to be mapped with the above mentioned types. Below is the mapping which is currently used to have better data aggregation.


***
Data Type

***
* Int32 mapped to Int64
* Int64 mapped to Int64
* Money mapped to Double
* Decimal mapped to Double
* Float mapped to Double
* Single mapped to Double
* Boolean mapped to bool
* bit mapped to bool
* DateTime mapped to DateTime
* smallDateTime mapped to DateTime
* String mapped to string

Remaining all other data types will be mapped to string by **default**.
