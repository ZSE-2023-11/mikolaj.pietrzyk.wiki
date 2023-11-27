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