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
![Grpc 1](https://user-images.githubusercontent.com/60681701/129472482-4e4865a6-6983-43f8-abd8-9c53a342c210.png)

### Request 
```json
{
  "pagination": 1,
  "searchword": "Bat"
}
```
### Response
```json

{
  "list": [
    {
      "Title": "Bat*21",
      "Year": "1988",
      "imdbID": "tt0094712",
      "Type": "movie",
      "Poster": "https://m.media-amazon.com/images/M/MV5BZDRmNjYwZDktOTYxZi00MTdlLWI5ZjYtYWU4MDE5MDc5NGM3L2ltYWdlXkEyXkFqcGdeQXVyNjQzNDI3NzY@._V1_SX300.jpg"
    },
    {
      "Title": "The Bat",
      "Year": "1959",
      "imdbID": "tt0052602",
      "Type": "movie",
      "Poster": "https://m.media-amazon.com/images/M/MV5BYWY3N2M0MzktZjkxNi00MjNlLTg2ZjctZGVjZTZhNzZiMDc4XkEyXkFqcGdeQXVyMDI2NDg0NQ@@._V1_SX300.jpg"
    }

   ....

  ],
  "trxid": "20210815090811",
  "error_code": "0",
  "error_message": "success"
}
```
## Invalid Flow (invalid pagination value)
![Grpc 2](https://user-images.githubusercontent.com/60681701/129472484-e3fc5df0-89f5-42e2-b715-0331e15364db.png)
### Request 
```json
{
  "pagination": -1,
  "searchword": "Bat"
}
```

### Response
```json
{
  "list": [],
  "trxid": "20210815091236",
  "error_code": "1",
  "error_message": "pagination cannot lower than 0 or equal 0"
}
```
## Invalid Flow (invalid searchword value)
![grpc 3](https://user-images.githubusercontent.com/60681701/129472486-58136e4e-d9c2-4e45-9be1-626d4460a957.png)
### Request 
```json
{
  "pagination": -1,
  "searchword": ""
}
```

### Response
```json
{
  "list": [],
  "trxid": "20210815091438",
  "error_code": "2",
  "error_message": "searchword cannot be null"
}
```

# Test Rest
## Valid Flow
![post 1](https://user-images.githubusercontent.com/60681701/129472488-fee9b203-46b8-4ac6-ab97-a5e471a878e7.png)

### Request 
```json
{
  "pagination": 1,
  "searchword": "Bat"
}
```
### Response
```json
{
    "trxid": "20210815091747",
    "errorCode": "0",
    "errorMessage": "success",
    "list": [
        {
            "Title": "Bat*21",
            "Year": "1988",
            "imdbID": "tt0094712",
            "Type": "movie",
            "Poster": "https://m.media-amazon.com/images/M/MV5BZDRmNjYwZDktOTYxZi00MTdlLWI5ZjYtYWU4MDE5MDc5NGM3L2ltYWdlXkEyXkFqcGdeQXVyNjQzNDI3NzY@._V1_SX300.jpg"
        },
        {
            "Title": "The Bat",
            "Year": "1959",
            "imdbID": "tt0052602",
            "Type": "movie",
            "Poster": "https://m.media-amazon.com/images/M/MV5BYWY3N2M0MzktZjkxNi00MjNlLTg2ZjctZGVjZTZhNzZiMDc4XkEyXkFqcGdeQXVyMDI2NDg0NQ@@._V1_SX300.jpg"
        }
       
     ....

    ]
}
```
## Invalid Flow (invalid pagination value)
![post 2](https://user-images.githubusercontent.com/60681701/129472489-6791fd0b-47f5-4a46-b5f7-e523be730132.png)
### Request 
```json
{
  "pagination": -1,
  "searchword": "Bat"
}
```

### Response
```json
{
    "trxid": "20210815091829",
    "errorCode": "1",
    "errorMessage": "pagination cannot lower than 0 or equal 0",
    "list": []
}
```

## Invalid Flow (invalid searchword value)
![post 3](https://user-images.githubusercontent.com/60681701/129472491-83d402fc-dfe8-40a5-a678-a5ea0681eb62.png)
### Request 
```json
{
  "pagination": 1,
  "searchword": ""
}
```
### Response
```json
{
    "trxid": "20210815091844",
    "errorCode": "2",
    "errorMessage": "searchword cannot be null",
    "list": []
}
```
