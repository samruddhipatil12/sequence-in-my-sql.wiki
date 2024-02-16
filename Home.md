# SEQUENCE in MYSQL 

  1. A sequence is a user created database object that can be shared by multiple users to generate integers.
  1. Can automatically generates unique numbers.
  1. It is sharable object.
  1. Used to create Primary Key Values.
  1. Primary Key Values contain only 'Unique' and 'Not Null' values.

  ## Different Features of Sequences 

  1. It may be in ascending or descending order.
  1. It can be used for multiple tables.
  1. Sequence numbers are stored and generated independently of tables.
  1. It saves time by reducing application code.
  1. It is used to generate unique integers.
  1. It is used to create an auto number field.
  1. Useful when you need to create a unique number to act as a primary key.
  1. Oracle provides an object called a Sequence that can generate numeric values. 
  1. The value generated can have maximum of 38 digits Provide intervals between numbers.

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
