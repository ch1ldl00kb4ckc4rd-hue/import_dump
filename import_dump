<?php
include 'config.php'; // koneksi ke MySQL

// Path file dump (ubah sesuai file hasil crawling)
$dumpFile = __DIR__ . "/dump.json";

// Baca file
if (!file_exists($dumpFile)) {
    die("File dump tidak ditemukan.");
}

$json = file_get_contents($dumpFile);
$data = json_decode($json, true);

if (!$data) {
    die("Format file tidak valid.");
}

$stmt = $conn->prepare("
    INSERT INTO leaked_data (nik, email, phone, source_url) 
    VALUES (?, ?, ?, ?)
");

foreach ($data as $row) {
    $nik = $row['nik'];
    $email = $row['email'];
    $phone = $row['phone'];
    $source = $row['source'];

    $stmt->bind_param("ssss", $nik, $email, $phone, $source);
    $stmt->execute();
}

echo "Import selesai: " . count($data) . " data dimasukkan.";
?>
