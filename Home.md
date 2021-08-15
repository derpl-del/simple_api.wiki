# API Documentation simple-api

### Request :
| Parameter     | Desc            | Type   | Example Value |
| ------------- |:---------------:| ------:| -------------:|
| pagination    | Page Search     | int    | 1             |
| searchword    | Tittle of Movie | string | Bat           |

### Respnse :
| Parameter     | Desc                     | Type    | Example Value  |
| ------------- |:------------------------:| -------:| --------------:|
| trxid	        | Transaction id of process| String  | 20210815090629 |
| error_code	| Error code of process    | String  | 0	      |
| error_message	| Error message of process | String  | success	      |
| list	        | Object of Movie	   | []Movie |		      |

### Movie :
| Parameter     | Desc                     | Type    | Example Value  |
| ------------- |:------------------------:| -------:| --------------:|
| tittle	| Tittle of Movie	   | String  |	Batman	      |
| Year	        | Year of Movie	           | String  |	1993	      |
| imdbID	| imdbID of Movie	   | String  |	tt0105655     |
| Type	        | Type of Movie	           | String  |	movie	      |
| Poster	| Poster of Movie	   | String  |	url	      |

# Test GRPC
## Valid Flow




