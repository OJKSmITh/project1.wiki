## DB

![DB](https://user-images.githubusercontent.com/116360355/210207056-033b6fc6-be15-4af6-8152-daa46c350465.png)

## DB 설계 
-board
```sql
CREATE TABLE board(
    idx int(11) AUTO_INCREMENT PRIMARY KEY,
    subject VARCHAR(150) NOT NULL,
    content VARCHAR(150) NOT NULL,
    writer VARCHAR(150) NOT NULL,
    registerDate DATETIME NOT NULL default now(),
    hit int(11) default 0,
);
 ```
 - user 

 ```sql
CREATE TABLE user(
    idx int(11) AUTO_INCREMENT PRIMARY KEY,
    userId VARCHAR(150) NOT NULL,
    userPw VARCHAR(150) NOT NULL,
    userName VARCHAR(150) NOT NULL,
    nickName VARCHAR(150) NOT NULL,
    birth VARCHAR(150) NOT NULL,
    gender VARCHAR(150) NOT NULL,
    phoneNum VARCHAR(150) NOT NULL,
    telNum VARCHAR(150) NOT NULL,
    level int(11) default 0,
    image VARCHAR(150) NOT NULL,
);
```