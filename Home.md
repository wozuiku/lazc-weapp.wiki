Welcome to the lazc-weapp wiki!

create database weapp

create table wx_lt_type(
 id int primary key auto_increment,
 type_code varchar(100),
 type_name varchar(1000)
 );
 
 
 create table wx_lt_type_item(
 id int primary key auto_increment,
 type_id int,
 type_item_code varchar(100),
 type_item_name varchar(1000)
 );
 
 
 create table wx_lt_chat_item(
 id int primary key auto_increment,
 type_item_id int,
 chat_item varchar(4000),
 vate_up int,
 vate_down int
 );