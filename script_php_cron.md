Script PHP untuk kirim data ke silacak dari gpsserver.
```
<?php
// /send_gps_loop.php
date_default_timezone_set('Asia/Jakarta');
$now = date('Y-m-d H:i:s');

// ================== CONFIG ==================
$dbHost = "localhost";
$dbUser = "gpsserver";
$dbPass = "salmonwolf";
$dbName = "gpsserver";

$userId = 12143;

$apiUrl = "http://silacak.menlhk.go.id/v1/postGPSData";
$apiKey = "6281111a-9eb4-4157-b513-056b8ab70622";

$logFile = "/var/log/gps_sender.log";
$debug   = true; // set false jika sudah production
// ============================================

// helper log
function writeLog($message)
{
    global $logFile;
    $time = date("Y-m-d H:i:s");
    file_put_contents(
        $logFile,
        "[{$time}] {$message}\n",
        FILE_APPEND | LOCK_EX
    );
}

// debug log
function debugLog($message)
{
    global $debug;
    if ($debug) {
        writeLog("DEBUG: {$message}");
    }
}

// mapping HTTP status
function httpStatusText($code)
{
    switch ($code) {
        case 200:
            return "OK";
        case 400:
            return "Bad Request";
        case 401:
            return "Unauthorized";
        case 404:
            return "Not found";
        case 405:
            return "Method Not Allowed";
        case 406:
            return "Not acceptable";
        case 199:
            return "FAIL";
        default:
            return "UNKNOWN";
    }
}

// ================== START ==================
writeLog("SCRIPT START");

// koneksi database
debugLog("Connecting to database {$GLOBALS['dbName']}@{$GLOBALS['dbHost']}");

$mysqli = new mysqli($dbHost, $dbUser, $dbPass, $dbName);
if ($mysqli->connect_error) {
    writeLog("199 FAIL DB CONNECTION: " . $mysqli->connect_error);
    exit(1);
}
debugLog("Database connected");

// prepare query
$sql = "
    SELECT
        uo.imei,
        o.lat,
        o.lng,
        o.speed,
        o.dt_tracker
    FROM gs_user_objects uo
    INNER JOIN gs_objects o ON o.imei = uo.imei
    WHERE uo.user_id = ?
      AND o.lat IS NOT NULL
      AND o.lng IS NOT NULL
";

debugLog("Preparing SQL query");

$stmt = $mysqli->prepare($sql);
if (!$stmt) {
    writeLog("199 FAIL PREPARE: " . $mysqli->error);
    exit(2);
}

$stmt->bind_param("i", $userId);
debugLog("Executing query for user_id={$userId}");

$stmt->execute();

$result = $stmt->get_result();
if (!$result) {
    writeLog("199 FAIL EXECUTE: " . $stmt->error);
    exit(3);
}

debugLog("Total rows fetched: " . $result->num_rows);

// timezone
$tzLocal = new DateTimeZone("Asia/Jakarta");
$tzUTC   = new DateTimeZone("UTC");

$counter = 0;

while ($row = $result->fetch_assoc()) {
    $counter++;
    debugLog("Processing row #{$counter} IMEI {$row['imei']}");

    // konversi waktu
    $dt = DateTime::createFromFormat(
        "Y-m-d H:i:s",
        $row["dt_tracker"],
        $tzLocal
    );
    $dt->setTimezone($tzUTC);

    $payloadArr = [
        "avl_code"     => $row["imei"],
        "lat"          => (float)$row["lat"],
        "lng"          => (float)$row["lng"],
        "speed"        => (string)$row["speed"],
        "time_integer" => $dt->getTimestamp()
    ];

    $payload = json_encode($payloadArr);

    writeLog("SEND IMEI {$row['imei']} PAYLOAD: {$payload}");
    debugLog("Initializing cURL");

    $ch = curl_init($apiUrl);

    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_POST           => true,
        CURLOPT_POSTFIELDS     => $payload,
        CURLOPT_HTTPHEADER     => [
            "Content-Type: application/json",
            "x-api-key: {$apiKey}",
            "Content-Length: " . strlen($payload)
        ],
        CURLOPT_CONNECTTIMEOUT => 10,
        CURLOPT_TIMEOUT        => 30,
    ]);

    debugLog("Sending request to API");

    $response = curl_exec($ch);
    $curlErr  = curl_error($ch);
    $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);

    curl_close($ch);

    debugLog("Response received HTTP_CODE={$httpCode}");

    if ($curlErr) {
        writeLog("199 FAIL IMEI {$row['imei']} CURL_ERROR: {$curlErr}");
    } else {
        writeLog("{$httpCode} " . httpStatusText($httpCode) .
            " IMEI {$row['imei']} RESPONSE: {$response}");
    }

    debugLog("Sleeping 500ms before next loop");
    usleep(500000);
}

debugLog("Processed total {$counter} rows");

// cleanup
$result->free();
$stmt->close();
$mysqli->close();

writeLog("SCRIPT FINISHED");

```
