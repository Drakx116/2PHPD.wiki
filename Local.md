Fichier db.php, à la racine du projet.

`<?php`

`$dsn = 'mysql:host=localhost;port=3306;dbname=DB_NAME;';`
`$username = 'DB_USER';`
`$password = 'DB_PASSWORD';`

`try`
`{`
    `$db = new PDO(`
        `$dsn,`
        `$username,`
        `$password`
    `);`
`}`

`catch (Exception $e) {`
    `die('<strong>Error with the data base connection :</strong> ' . $e->getMessage());`
`}`