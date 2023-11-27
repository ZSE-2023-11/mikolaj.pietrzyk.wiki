# Zadanie4
## Przedstawić przykłady kodu do zapisu zaszyfrowanych danych w bazie
```php
<?php
// Dane do zapisania w bazie
$username = "example_user";
$password = "tajneHaslo";

// Haszowanie hasła z użyciem algorytmu PASSWORD_BCRYPT
$hashedPassword = password_hash($password, PASSWORD_BCRYPT);

// Przykładowy SQL do zapisania danych
$sql = "INSERT INTO users (username, password) VALUES (?, ?)";

// Sprawdzenie, czy zapytanie SQL jest poprawne
if ($stmt = $conn->prepare($sql)) {
    // Wiązanie parametrów i wykonanie zapytania
    $stmt->bind_param("ss", $username, $hashedPassword);
    if ($stmt->execute()) {
        echo "Dane zaszyfrowane zapisane do bazy.";
    } else {
        echo "Błąd podczas zapisywania danych: " . $stmt->error;
    }
    // Zamknięcie połączenia z bazą danych
    $stmt->close();
} else {
    echo "Błąd przy przygotowywaniu zapytania SQL: " . $conn->error;
}

// Zamknięcie połączenia z bazą danych
$conn->close();
?>
```
## Przedstawić kod sprawdzający dane logowania z szyfrowaniem
```php
<?php
// Dane logowania z formularza (przykład)
$inputUsername = "example_user";
$inputPassword = "tajneHaslo";

// Pobranie danych użytkownika z bazy danych
$sql = "SELECT * FROM users WHERE username = ? AND password = ?";
$stmt = $conn->prepare($sql);
$stmt->bind_param("ss", $inputUsername, $inputPassword);
$stmt->execute();
$result = $stmt->get_result();

if ($result->num_rows > 0) {
    // Użytkownik istnieje i hasło jest prawidłowe
    echo "Logowanie udane. Witaj, " . $inputUsername . "!";
} else {
    // Użytkownik nie istnieje lub hasło jest nieprawidłowe
    echo "Nieprawidłowy użytkownik lub hasło.";
}

// Zamknięcie połączenia z bazą danych
$stmt->close();
$conn->close();
?>
```