How is the data stored in the database? 

The each database has own directory according the name.

**/ROOT_DIRECTORY/databaseone**<br>
**/ROOT_DIRECTORY/databasetwo**

In the database directory stores tables. Each table has own file with **.ddd** extension.

The table structure:
The block size by default equals 16 KB.

First (BLOCK_SIZE * 1024) KB reserved for metadata. By default it is 16384.

For indexes metadata reserved 1024 bytes from **(**(BLOCK_SIZE - 2) * 1024; (BLOCK_SIZE - 1) * 1024**]**<br>
For fields metadata reserved 1024 bytes from **(**(BLOCK_SIZE - 1) * 1024; (BLOCK_SIZE * 1024)**]**


