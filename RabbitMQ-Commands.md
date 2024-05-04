1. To stop RabbitMQ application type the following command<br>
   ```
   rabbitmqctl stop_app
   ```
   
2. To start the application type the following command<br>
   ```
   rabbitmqctl start_app
   ```

3. To Reset RabbitMQ type the following commands<br>
    * Stop the application
    * Type ``` rabbitmqctl reset ```
    * Start the application
    * It will remove all queues, exchanges etc

4. To setup a new user type the following command<br>
   ```
   rabbitmqctl add_user test 123456
   ```
   username: test password: 123456

5. To set user tag type the following command<br>
    ```
    rabbitmqctl set_user_tags test administrator
    ```
6. To set up permissions(read, write) for user type the following command<br>
   ```
   rabbitmqctl set_permissions -p / test ".*" ".*" ".*"
   ```