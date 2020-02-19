AirLines --> AirIndia,Indigo etc
Types--> domestic,intenational
Master Data --> Seating pattern,types
Transaction table --> seats booked

content negotiation in web api


1. Master datatable for seat pattern based on flight type
2. Airlines data 
3. Transaction data to identify the seat booked

https://www.c-sharpcorner.com/uploadfile/john_charles/mocking-in-net-with-moq/


class SeatingPattern
long --> Id
string--> SeatNum
string --> Position
String--> RowName

Class AirLines
long --> Id
string--> Name

Class Type
long --> Id
string --> Name

Class AirLinesSeating
long --> Id
long --> AirLinesId
long--> SeatingPatternId
long --> TypeId

class ReservedSeats
long --> Id
long --> AirLineSeatingId
long--> UserId -- optional



