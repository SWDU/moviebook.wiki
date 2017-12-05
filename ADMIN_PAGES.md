1. DB 변경. 밑에 SEATS table sql 확인하세용

////////// SEATS table sql ////////////

create database if not exists movie_database;
use movie_database;

drop table if exists SEATS;
create table SEATS(

   M_NUM int,               # 스케쥴
   THEATER int,            # 상영관   (PK)
   SEAT int,               # 좌석 번호 (PK)
   FLAG int,               # 예매유무
   primary key (M_NUM,SEAT)

);

//////////

2. DB에 좌석이나 스케쥴 따로 insert 할 필요 없음. admin 오늘 올린것들 다 받아서 빈 db에 하나씩 넣으면 됩니다.
   영화 추가 -> 영화스케쥴 추가(좌석 알아서 만들어짐)
   영화스케쥴 삭제시 해당 좌석들도 삭제됨
   영화 삭제시 해당 영화스케쥴 및 해당 좌석들도 삭제됨