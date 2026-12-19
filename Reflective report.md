# Holiday maker - reflective report

## Pool and restaurant

The pool and reataurant amenities are in a separate table connected to the hotel through a connection table. It requires a bit more complex queries to read hotel information and add a new amenity to a hotel, but it makes it alot easier to add new types of amenities, without having to change the database design.

## Differences between the group design and mine

* I changed all the names in the database (tables, columns etc.) to snake case, to be consistent and follow the standard convention.

* *customers.id* became *customers.customer_number* for the simple reason that it's always called customer number in real applications and since the customer number is always unique, it's a natural choice for a primary key. In some applications, the customer number is a string where different parts have different meaning, but for this application a simple autoincrementing integer value works fine.

* All integer values are *UNSIGNED* because there's no need for negative values.

* *email* and *phone* are nullable, because the customer may only want to enter one of them. The *distance_to_\** and *rating* columns are nullable, because they don't have to be populated and usually aren't when a hotel is newly added.

* I made most of the string columns shorter, because they don't need to be 255 characters long.

## Find and book available rooms

The query for finding available rooms is split into several different strings that are put together when the query is needed. This accomodates the optional parameters for the search, e.g. if the hotel has a pool or a restaurant, joins have to be added at the end of the FROM clause. If the distance parameters are to be used, they are added to the WHERE clause and the 3 different ORDER BY clauses are in their own strings, so either one can be used (or all 3 omitted, if I wanted to use an unsorted search).

I use "FOR UPDATE" at the end of 2 queries inside a transaction to keep the selected room locked while adding the booking, to make sure the room can't be double booked.

## Design changes during development

* For a while, i used an enum *status* for the bookings, with the values *available*, *booked* and *cancelled*. I later discovered that *available* was never used, and with only 2 options, a boolean is enough, so I settled on *cancelled*.

* When I started writing the C# program, I had an idea about creating the customer class containing a list of bookings and the hotel class containing a list of rooms. I quickly discovered that this approach would create too much overhead and would be impractical, considering the program doesn't store the information from the database over time, but rather reads the information it needs when it needs it. It was just easier and more practical to let the classes mirror the database tables (aside from the naming conventions, of course).

## Possible improvements

I chose to not use async/await for the database calls, because it spreads back up the stack. I would have to use it for every function that has a database call somewhere down the stack. In a project where performance is an issue, I would add it, of course, but in this one it wouldn't make a noticable difference.

I would also change the table classes (Customer, Booking, Hotel and Room) to records, since they don't have any functionality other than containing information.

## AI assistance

I used Claude Code during the development to help me check the quality of the source code, but mostly to find problems and suggest improvements in the SQL-queries.

## My ER-diagram

![image](ER-diagram%20-%20Tomas%20Törnkvist.png)

## The groups ER diagram

![image](ER-diagram%20-%20MAIMA26-Kunskapskontroll-3-grupp2.png)
