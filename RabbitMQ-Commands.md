1. To stop RabbitMQ application type the following command<br>
   _** ```diff rabbitmqctl stop_app``` **_ 

2. To start the application type the following command<br>
    _**rabbitmqctl start_app**_

3. To Reset RabbitMQ type the following commands<br>
    * Stop the application
    * Type _**rabbitmqctl reset**_
    * Start the application
    * It will remove all queues, exchanges etc

4. To setup a new user type the following command<br>
   _**rabbitmqctl add_user test 123456**_<br>
   username: test password: 123456
   