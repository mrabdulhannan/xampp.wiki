# 🚧 Error Fixing in XAMPP: MySQL Shutdown Unexpectedly

### Encountering the dreaded "MySQL shutdown unexpectedly" error in XAMPP can be frustrating, but fear not! Here's a simple solution to get your MySQL database up and running smoothly again:

**Error:**

`
Error: MySQL shutdown unexpectedly.
`

**Solution:**

1. Open the XAMPP Shell by clicking the Shell button in your XAMPP Control Panel.
2. Execute the following command in the Shell:


`mysqld --console --skip-grant-tables --skip-external-locking
`

This command will help repair your MySQL database.
3. Keep the command line window open and click on the Shell button in the Control Panel again to open a second command line window.
4. In the new window, execute the following command:


`mysqlcheck -r --databases mysql --use-frm
`

This command will perform repairs on your MySQL databases.
5. After executing these commands, you can close both command line windows.
Try starting MySQL again normally from your XAMPP Control Panel.
With these steps, you should be able to resolve the MySQL shutdown error in XAMPP and get back to your development work seamlessly!