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

// Połączenie z bazą danych (przykład)
$conn = new mysqli("host", "username", "password", "database");

// Sprawdzenie, czy użytkownik istnieje
$sql = "SELECT * FROM users WHERE username = ?";
$stmt = $conn->prepare($sql);
$stmt->bind_param("s", $inputUsername);
$stmt->execute();
$result = $stmt->get_result();

if ($result->num_rows > 0) {
    // Użytkownik istnieje, sprawdź hasło
    $row = $result->fetch_assoc();
    $hashedPassword = $row['password'];
    $salt = $row['salt'];

    // Sprawdzenie hasła z użyciem funkcji password_verify
    if (password_verify($inputPassword . $salt, $hashedPassword)) {
        echo "Logowanie udane. Witaj, " . $inputUsername . "!";
    } else {
        echo "Nieprawidłowe hasło.";
    }
} else {
    // Użytkownik nie istnieje
    echo "Nieprawidłowy użytkownik.";
}

// Zamknięcie połączenia z bazą danych
$stmt->close();
$conn->close();
?>

<?php
// Funkcja do generowania soli
function generateSalt($length = 16)
{
    return bin2hex(random_bytes($length));
}

// Funkcja do dodawania użytkownika do bazy danych
function addUserToDatabase($conn, $inputUsername, $inputPassword)
{
    // Generowanie soli
    $salt = generateSalt();

    // Haszowanie hasła z użyciem soli
    $hashedPassword = password_hash($inputPassword . $salt, PASSWORD_DEFAULT);

    // Dodanie użytkownika do bazy danych
    $sql = "INSERT INTO users (username, password, salt) VALUES (?, ?, ?)";
    $stmt = $conn->prepare($sql);
    $stmt->bind_param("sss", $inputUsername, $hashedPassword, $salt);
    $stmt->execute();

    echo "Użytkownik dodany do bazy danych.";

    // Zamknięcie połączenia z bazą danych
    $stmt->close();
}
?>
```