![Untitled (1)](https://user-images.githubusercontent.com/48869138/154135977-69b4ccb5-389d-48a1-8921-d21d03935aaf.png)


## User
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| full_name | string(32) | not null |
| username | string(30) | not null, unique |
| email | string(32) | unique |
| phone_number | string(10) | unique |
| password_hash | binary | not null |
| bio | text(150) | |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## Image
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| user_id | string(32) | not null |
| caption | string(2200) | |
| image_data | bytea | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* `user_id` references `user.id`  



## friend
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| user_id1 | integer | not null, foreign key |
| user_id2 | integer | not null, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* `user_id1` references `user.id`  
* `user_id2` references `user.id`




## Like
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| image_id | integer | not null, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* `user_id` references `user.id`  
* `image_id` references `image.id`


## Comment
| column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| comment | string(2200) | not null |
| user_id | integer | not null, foreign key |
| image_id | integer | not null, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* `user_id` references `user.id`
* `image_id` references `image.id`









