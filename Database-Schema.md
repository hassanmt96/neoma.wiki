## User

| column name  	| key     	| details          	|
|--------------	|---------	|------------------	|
| id           	| int     	| Primary Key      	|
| username     	| string  	| Not null, unique 	|
| email        	| string  	| Not null, unique 	|
| password     	| string  	| Not null         	|


## Team 

| column name  	| key    	| details          	|
|--------------	|--------	|------------------	|
| id           	| int    	| Primary Key      	|
| name         	| string 	| Not null, unique 	|
| description  	| text   	| Not null         	|


## Team Member(joined table)

| column name  	| key  	| details                	|
|--------------	|------	|------------------------	|
| id           	| int  	| Primary Key            	|
| teamId       	| int  	| Foreign key to Team.id 	|
| userId       	| int  	| Foreign key to User.id 	|

## Tasks
 
| column name  	| key     	| details                   	|
|--------------	|---------	|---------------------------	|
| id           	| int     	| Primary Key               	|
| name         	| string  	| Not null, unique          	|
| description  	| text    	| Not null                  	|
| deadline     	| date    	| Not null                  	|
| projectId    	| int     	| Foreign Key to Project.id 	|
| creatorId    	| int     	| Foreign Key to User.id    	|
| completed    	| boolean 	| true or false value       	|
| assignedToId 	| int     	| Foreign Key to User.id    	|

## Project 

| column name  	| key    	| details                	|
|--------------	|--------	|------------------------	|
| id           	| int    	| Primary Key            	|
| name         	| string 	| Not null, unique       	|
| description  	| text   	| Not null               	|
| teamId       	| int    	| Foreign Key to Team.id 	|



