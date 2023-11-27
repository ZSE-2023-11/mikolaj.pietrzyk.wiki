# Zadanie4
## Przedstawić przykłady kodu do zapisu zaszyfrowanych danych w bazie(pomijamy connect tylko zapis)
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
    echo "Nieprawidłowy użytkownik."; 
} 
// Zamknięcie połączenia z bazą danych 
$stmt->close(); 
$conn->close(); 
?> 
```