S3 - Simple Storage Service:
————————————————————————————

-	An online, bulk storage service that you can access from almost any device
-	It is AWS primary storage service
-	You can store any type of file in S3
-	When you create a bucket, you must select a specific region for it to exist in. This means that any data that you upload to S3 bucket will be physically located in a data center in that region. 

Storage Class:
-------------
-	It represents the “classification” assigned to each Object in S3

Available Storage Classes:
--------------------------
-	Standard 
-	Standard-AI (Infrequent Access)
-	One-Zone-AI (Infrequent Access)
-	Intelligent-Tiering
-	Glacier

Standard:
--------
-	“eleven nine” 99.999999999& object durability 
-	99.99% object availability 
-	Is the most expensive storage class

Standard-IA (Infrequent Access):
-------------------------------
-	Designed for objects that you do not access frequently 
-	“eleven nine” 99.999999999& object durability 
-	99,90% object availability
-	 Is less expensive than the standard storage

One Zone-IA (Infrequent Access):
-------------------------------
-	Object Availability 99.99%
-	99.50% object availability 
-	Is -20% less expensive than the standard-IA storage class

Intelligent Tiering:
--------------------
-	“eleven nine” 99.999999999& object durability 
-	99.90% object availability
-	Pricing depends on the assigned storage class

Glacier:
--------
-	Long term archival storage
-	99.99% object availability  -	Is the cheapest S3 storage class (very low cost)


Object Durability:
-----------------
-	Is the % over a one year time period that a file stored in S3 will NOT be lost

Object Availability:
-------------------
-	Is the % over a one year time period that a file WILL BE ACCESSIBLE 

Object Sharing:
--------------
-	The ability to make any object publicly available via a URL link

Object Lifecycle:
----------------
-	Set rules to automatically transfer objects between storage classes at a defined time interval 

Object Versioning:
-----------------
-	Automatically keep multiple versions of an object (when enabled)

Benefits:
----------
-	Durab;e, Reliable, Scalable
-	Security (offers 3 different kinds of encryption
-	Integrate with almost all other was services
-	Easy to get data in and out of S3
-	Robust admin and access management options available