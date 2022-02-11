Users
Column Name	Data Type	Details
id	integer	not null, primary key
username	string	not null, unique
email	string	not null, indexed, unique
hashedPassword	string	not null
created_at	datetime	not null
updated_at	datetime	not null
Reviews
Column Name	Data Type	Details
id	integer	not null, primary key
spotId	integer	not null, foreign key
userId	integer	not null, foreign key
review	string	not null
created_at	datetime	not null
updated_at	datetime	not null
userId references users table
spotId references spots table
Bookings
Column Name	Data Type	Details
id	integer	not null, primary key
spotId	integer	not null, foreign key
userId	integer	not null, foreign key
startDate	datetime	not null
endDate	datetime	not null
created_at	datetime	not null
updated_at	datetime	not null
userId references users table
spotId references spots table
Spots
Column Name	Data Type	Details
id	integer	not null, primary key
name	string	not null
userId	integer	not null, foreign key
price	decimal	not null
address	string	not null
city	string	not null
state	string	not null
country	string	not null
created_at	datetime	not null
updated_at	datetime	not null
userId references users table
Images
Column Name	Data Type	Details
id	integer	not null, primary key
spotId	integer	not null, foreign key
url	string	not null
created_at	datetime	not null
updated_at	datetime	not null
spotId references spots table
