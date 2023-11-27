# zadanie 4 
## Kod do zapisu zaszyfrowanych danych w bazie
```php
<?php
// Dane do zapisania w bazie 
$username = "example_user"; 
$password = "tajneHaslo"; 
// Generowanie soli 
$salt = bin2hex(random_bytes(16)); 
// Haszowanie hasła z solą 
$hashedPassword = password_hash($password . $salt, PASSWORD_BCRYPT); 
// Przykładowy SQL do zapisania danych 
$sql = "INSERT INTO users (username, password, salt) VALUES (?, ?, ?)"; 
$stmt = $conn->prepare($sql); 
$stmt->bind_param("sss", $username, $hashedPassword, $salt); 
$stmt->execute(); 
echo "Dane zaszyfrowane zapisane do bazy."; 
// Zamknięcie połączenia z bazą danych 
$stmt->close(); 
$conn->close(); 
?>
```
## Kod sprawdzający dane logowania z szyfrowaniem
```php
<?php
// Dane logowania z formularza (przykład)
$inputUsername = "example_user";
$inputPassword = "tajneHaslo";

// Generowanie soli
$salt = generateSalt();

// Haszowanie hasła z użyciem soli
$hashedPassword = password_hash($inputPassword . $salt, PASSWORD_DEFAULT);

// Połączenie z bazą danych (przykład)
$conn = new mysqli("host", "username", "password", "database");

// Dodanie użytkownika do bazy danych
$sql = "INSERT INTO users (username, password, salt) VALUES (?, ?, ?)";
$stmt = $conn->prepare($sql);
$stmt->bind_param("sss", $inputUsername, $hashedPassword, $salt);
$stmt->execute();

echo "Użytkownik dodany do bazy danych.";

// Zamknięcie połączenia z bazą danych
$stmt->close();
$conn->close();

// Funkcja do generowania soli
function generateSalt($length = 16)
{
    return bin2hex(random_bytes($length));
}
?>
```