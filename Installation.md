Todo: Explain how to set up Twilio account, Google developer project, and how to connect the server to the internet using ngrok or a domain. Explain how to generate an app.secret_key

Linux:

1. Install MySQL 5.7 using these instructions: https://dev.mysql.com/doc/refman/5.7/en/linux-installation.html
2. Run `mysql` from your terminal. You may need a password to connect to your newly installed database. Follow these instructions for help: https://dev.mysql.com/doc/refman/5.7/en/connecting-disconnecting.html
3. At this point you should see a prompt like `mysql>`. Create the database.
```SQL
CREATE DATABASE lostnphoned;
```
4. Switch to the database.
```SQL
USE lostnphoned;
```
5. Create the tables that Lost-n-Phoned will use to store data.
```SQL
CREATE TABLE users (phone_number VARCHAR(15), token VARCHAR(255), refresh_token VARCHAR(255), token_uri VARCHAR(255), client_id VARCHAR(255), client_secret VARCHAR(255), scopes VARCHAR(255));
```
6. Create the MySQL user that the Python file will connect with, and give it permissions. Replace `MySQL_username_here` with whatever username you like. Replace `password` with a password, or delete it out leaving only `''` to have no password. 
```SQL
CREATE USER 'MySQL_username_here'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON lostnphoned.* TO 'MySQL_username_here'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
QUIT;
```
7. You should be back in your normal terminal prompt. Now clone the repository and open sql.py to configure it.
```bash
$ git clone https://github.com/ljacob15/lost-and-phoned.git
$ cd lost-and-phoned
$ nano sql.py
```
8. Near the top of the file is a function that looks like this:
```Python
def connect():
    """Connect to the database. Returns connection object."""
    connection = pymysql.connect(host='localhost',
                                 user='MySQL_username_here',
                                 password='',
                                 db='lostnphoned',
                                 charset='utf8mb4',
                                 cursorclass=pymysql.cursors.DictCursor)
    return connection
```
Edit the user and password arguments to be the username and password that you chose when you set up your MySQL user.

9. You're done! Run
```BASH
$ python3 sms.py
```