## Database
- Create a database called `cyg` in MySQL.
- Import the data from the file `/db/db.sql`.

## Connection file
- Create file `connection.php` and save it in the `/src/php/ctrl/`
- Insert the next code in the `connection.php` file.
```
$data = array(
    'host' => "host",
    'user' => "user",
    'password' => "password",
    'database' => "cyg"
);

$ser_con = mysqli_connect($data['host'], $data['user'], $data['password'], $data['database']);

unset($data);
```
- Edit the `data array` to fit the new environment.


**_Warning! Do NOT change the `$ser_con` variable name._**