# spots

column   | type    |       details        |
---------|---------|----------------------|
id       | integer | not null, primary key
title    | string  | not null         |
location | string  | not null |
price | float | not null |
num_guests | integer | not null
num_beds | integer | not null
num_baths | integer | not null
description | string | not null 
image_url | string |not null
host_id | integer | not null 
created_at | datetime | not null 
updated_at | datetime | not null 


# bookings

column   | type    |       details        |
---------|---------|----------------------|
id       | integer | not null, primary key
spot_id    | integer  | not null         |
check_in | datetime  | not null |
check_out | datetime | not null |
num_guests | integer | not null
created_at | datetime | not null 
updated_at | datetime | not null 

# reviews

column   | type    |       details        |
---------|---------|----------------------|
id       | integer | not null, primary key
spot_id    | integer  | not null         |
author_id | integer | not null |
body  | string | not null 
created_at | datetime | not null 
updated_at | datetime | not null 


# users

column   | type    |       details        |
---------|---------|----------------------|
id       | integer | not null, primary key
username   | string  | not null         |
email | string  | not null |
password_digest | string | not null |
session_token | string | not null
image_url | string |not null
created_at | datetime | not null 
updated_at | datetime | not null 