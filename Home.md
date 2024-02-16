# SEQUENCE in MYSQL 

  1. A sequence is a user created database object that can be shared by multiple users to generate integers.
  1. Can automatically generates unique numbers.
  1. It is sharable object.
  1. Used to create Primary Key Values.
  1. Primary Key Values contain only 'Unique' and 'Not Null' values.

  ## Syntax 
     
   CREATE SEQUENCE sequence_name

   START WITH initial_value

   INCREMENT BY increment_value

   MINVALUE minimum value

   MAXVALUE maximum value

   CYCLE|NOCYCLE ;

   INSERT into table_name VALUES (sequence_name.nextval);

  ## Example : 

   CREATE SEQUENCE seq_1

   start with 10

   increment by 10

   min value 1

   max value 100

   cycle ;

   INSERT into student VALUES (seq_1.nextval);
