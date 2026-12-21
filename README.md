<?php
/*
Dieses Skript ist ein Interface/Website zum Bücherscannen in Schulbüchereien/Schulbibliotheken, die für Ihre
Schüler das "Antolin"-Leseförderungsprogramm vom Westermann-Verlag nutzen.

Siehe auch das von Westermann zur Recherche angebotene Interface unter https://antolin.westermann.de.
Dieses bietet aktuell (Stand: Mai 2022) keine repetitive Eingabemöglichkeit für ISBN-Codes an.

Frage: Für wen ist dieses Skript gedacht?
Antwort: Mitarbeiter/Helfer in Schulbüchereien, deren Schulen am "Antolin"-Programm teilnehmen und deren Bibliothekssoftware
beim Listen/Einpflegen neuer Bücher keine automatische Datenpflege zum "Antolin"-Status des Buches bereitstellen.

Frage: Was kann dieses Skript besser als die Bücher-Suche unter https://antolin.westermann.de?
Antwort: Es geht viel schneller! Kein Hin- und Her-"Geklicke". Direkter Focus auf dem Eingabefeld für ISBN und nach erfolgter Suche sofort wieder scanbereit.

Informationen zu "Antolin" erhalten Sie unter: [www.antolin.de](https://www.antolin.de) (ein Angebot der Westermann Gruppe © Westermann Bildungsmedien Verlag GmbH)

Der Autor nutzt die Bibliothekssoftware Perpustakaan Version 5.X, siehe https://must.de/default.html?Lib.htm
Perpustakaan liest die Antolin-CSV-Datei automatisiert ein, nutzt diese Daten jedoch aktuell nur im Suchbereich.
Beim Listen der Bücher gibt es leider keine Datenübernahme, man muss die Antolin-Klassenstufe manuell recherchieren und eintragen.
Die "Antolin"-Bücher erhalten bei uns eine farbliche Kennzeichnung auf dem Buchrücken, damit die Kinder die Bücher leicht
identifizieren können.

Dieses Skript wird Ihnen zur Verfügung gestellt von: Georg Künzel <schulbuecherei@7days-24hours.com>, © 2022

Dieses Programm ist Freie Software: Sie können es unter den Bedingungen der GNU General Public License, wie von der Free Software Foundation,
Version 3 der Lizenz oder (nach Ihrer Wahl) jeder neueren veröffentlichten Version, weiter verteilen und/oder modifizieren.

Dieses Programm wird in der Hoffnung bereitgestellt, dass es nützlich sein wird, jedoch OHNE JEDE GEWÄHR,; sogar ohne die implizite Gewähr
der MARKTFÄHIGKEIT oder EIGNUNG FÜR EINEN BESTIMMTEN ZWECK. Siehe die GNU General Public License für weitere Einzelheiten.

Sie sollten eine Kopie der GNU General Public License zusammen mit diesem Programm erhalten haben. Wenn nicht, siehe <https://www.gnu.org/licenses/>.

Änderungen Dezember 2026:
- ISBN-Suche: Spalten "isbn-10"/"isbn-13" wurden ohne Quotierung als Rechnung "isbn minus 10" gelesen. Jetzt wird die Eingabe
  normalisiert (Bindestriche/Leerzeichen weg, x->X, EAN-Zusatzcode weg) und gegen die Spalten "isbn" und "isbn13" gesucht,
  ISBN-10 und ISBN-13 werden dabei gegenseitig umgerechnet. Beide Spalten erhalten beim Import einen Index.
- PHP 8: sha1($salt+date()) brach mit TypeError ab (+ statt .), count() auf PDOStatement ebenso. utf8_encode() ersetzt.
- Download erst in eine .neu-Datei, Übernahme nur bei HTTP 200 und genug Zeilen. Vorher wurde bei Fehlschlag die CSV
  geleert und die Tabelle trotzdem gelöscht.
- MySQL: DROP/CREATE TABLE beenden eine Transaktion, daher jetzt vor beginTransaction().
- Ausgaben mit htmlspecialchars(), Tabellenname aus $table statt fest im SELECT.

*/

// Fehlermeldungen anzeigen
//error_reporting(E_ALL); // aktivieren für maximale Fehlerdarstellung
//ini_set('display_errors', true);  // aktivieren für maximale Fehlerdarstellung

// ################################################ Start Konfiguration ################################################
// Grunddaten für Ihre Installation
//$dbtype="mysql"; // manuell einstellen für forcierte Datenbank-Auswahl, standardmäßig ist dieser Wert auskommentiert, Wertebereich: mysql/sqlite
$csv = "db/antolingesamt.csv"; // Pfad und Dateiname für die CSV-Quelldatei (die vom Westermann-Verlag zum Download angeboten wird) auf Ihrem Webserver

// für Sqlite-Verwendung:
$datenbank = "db/antolin.db"; // Pfad und Dateiname für Sqlite-Datei/Datenbank auf Ihrem Webserver
// für MySQL-Verwendung:
$host     = "localhost";
$db       = "datenbankname";
$user     = "datenbankbenutzer";
$password = "datenbankkennwort";

$update_user=true; // Benutzer darf DB aktualisieren, Wertebereich: true/false
$table = "antolingesamt"; // Tabellenname für die Antolin-Daten, frei wählbar
$minrows = 100000; // Mindestanzahl Datensätze in Tabelle
$salt = "#dh§G98_HzId?_89"; // "Salz"/Ergänzungswert für SHA1-Berechnung des Update-Get-Parameters
$tage_bis_csv_datei_alt = 2; // nach diesem Wert in Tagen wird ein Update angeboten (sofern $update_user=true)

// Antolin-Quelldaten
$url  = 'https://antolin.westermann.de/all/downloads/antolingesamt.csv';
$delimiter = ';'; // CSV-Trennzeichen in der Antolin-Datei
// ################################################ Ende Konfiguration ################################################


// ab hier hoffentlich keine Änderung notwendig
$updateprozess = false; // Initialisierungswert: kein Update der DB notwendig
$updatefaehig = false; // Initialisierungswert: DB nicht schreibbar
$anzahleintraege = 0; // Anzahl Datenbankeinträge
$meldung = ""; // Meldungen aus Download/Import für die Anzeige

// Ausgabe für HTML absichern
function h($text) {
	return htmlspecialchars((string)$text, ENT_QUOTES, 'UTF-8');
	}

if (! extension_loaded('pdo')) {
	die("Kein PDO-Support im PHP vorhanden. Bitte installieren!");
	}
elseif ( (! extension_loaded('pdo_sqlite')) && (! extension_loaded('pdo_mysql')) ) {
	die("Kein PDO-Support f&uuml;r Mysql oder Sqlite im PHP vorhanden. Bitte installieren oder f&uuml;r anderen SQL-Server dieses Skript ab&auml;ndern (&#36;dbtype auf mysql stellen, &#36;dsn anpassen und diesen Check ausschalten)");
	}

if ((in_array("sqlite",PDO::getAvailableDrivers()) && (! isset($dbtype))) || (isset($dbtype) && ($dbtype=="sqlite"))) {
	$dbtype = "sqlite"; // ab hier gilt die erkannte Datenbank
	// Schreibrechte überprüfen
	$updatefaehig=true;
	if (! is_file($datenbank)) {
		echo "<p><b>Sqlite-Datenbank nicht vorhanden, versuche Update-Prozess zu starten...</b></p>";
		}
	@touch ($datenbank);
	if (! is_writable($datenbank)) {
	  	// Schreibrechte setzen
		if (! @chmod($datenbank, 0666)) {
			$updatefaehig=false;
	  		}
		}
	try {
		$pdo = new PDO('sqlite:'.$datenbank);
		$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
		}
	catch (PDOException $e) {
		die("Kein Connect zu Sqlite-Datenbank m&ouml;glich. Manuell auf MySQL-Verwendung umstellen (&#36;dbtype=mysql) oder Sqlite-Datenbank unter <i>".h($datenbank)."</i> kontrollieren!<br>Sqlite-Ausgabe: ".h($e->getMessage()));
		}
	// check für nicht updatefähige Datenbank
	if ($updatefaehig==false) {
		try {
			$error=false;
			$statement = $pdo->query("SELECT name FROM sqlite_master WHERE type = 'table' and name='".$table."';");
			if($statement->fetch(PDO::FETCH_ASSOC)===false) {
				$error=true;
				}
			else {
				$statement = $pdo->query("SELECT count(*) as anzahl FROM ".$table.";");
				$result = $statement->fetch(PDO::FETCH_ASSOC);
				if (($anzahleintraege = (int)$result["anzahl"]) < $minrows) {
					$error=true;
					}
				}
			if($error==true) {
				die("Die Sqlite-Datenbank ist nicht schreibbar (somit nicht updatef&auml;hig) und die ".h($table)."-Tabelle hat zu wenig (".$anzahleintraege.") Eintr&auml;ge. Die Tabelle bitte manuell mit Daten f&uuml;llen!");
				}
			}
		catch (PDOException $e) {
			die("Die Sqlite-Datenbank ist nicht schreibbar (somit nicht updatef&auml;hig) und die ".h($table)."-Tabelle konnte nicht gelesen werden. Die Tabelle bitte manuell mit Daten f&uuml;llen!");
			}
		}
	// check für updatefähige Datenbank
	else {
		try {
			$statement = $pdo->query("SELECT count(*) as anzahl FROM ".$table.";");
			$result = $statement->fetch(PDO::FETCH_ASSOC);
			if (($anzahleintraege = (int)$result["anzahl"]) < $minrows) {
				$updateprozess = true;  // Update der DB ist notwendig
				}
			}
		catch (PDOException $e) {
			echo "<p><b>".h($table)."-Tabelle in Sqlite-Datenbank konnte nicht gelesen werden, versuche Tabelle neu aufzubauen. Fehlermeldung:<br></b>".h($e->getMessage())."</p>";
			$updateprozess = true;  // Update der DB ist notwendig
			}
		}
	}
elseif ((in_array("mysql",PDO::getAvailableDrivers()) && (! isset($dbtype))) || (isset($dbtype) && ($dbtype=="mysql"))) {
	$dbtype = "mysql"; // ab hier gilt die erkannte Datenbank
	$dsn = "mysql:host=$host;dbname=$db;charset=utf8mb4";
	try {
		$options = [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION];
		$pdo = new PDO($dsn, $user, $password, $options);
		$updatefaehig=true;
		}
	catch (PDOException $e) {
		die("Kein Connect zu MySQL-Datenbank m&ouml;glich. Nachfolgenden Fehler beheben oder auf Sqlite umstellen (hierzu &#36;dbtype=sqlite setzen oder auskommentieren)!<br>MySQL-Ausgabe: ".h($e->getMessage()));
		}
	// CHECK mysql, ob Tabelle vorhanden
	$statement = $pdo->query("SHOW TABLES LIKE '".$table."';");
	$result = $statement->fetch(PDO::FETCH_NUM);
	if (($result===false) || (trim($result[0])<>$table)) {
		$updateprozess = true;  // Update der DB ist notwendig
		}
	else {
		$statement = $pdo->query("SELECT count(*) as anzahl FROM ".$table.";");
		$result = $statement->fetch(PDO::FETCH_ASSOC);
		if (($anzahleintraege = (int)$result["anzahl"]) < $minrows) {
			$updateprozess = true;  // Update der DB ist notwendig
			}
		}
	}
 else {
	die("Weder Mysql- noch Sqlite-Unterst&uuml;tzung in PHP gefunden. Somit ist das Skript nicht lauff&auml;hig!");
	}

// Kontrolle der lokalen und remote CSV Datei
$filetime = "<span class='bold'>unbekannt</span>";
$checkremote=true;
$csvveraltet=true; // keine CSV-Datei gilt als veraltet
$update=""; // Standard: kein Update notwendig, CSV vorhanden und nicht veraltet
if (file_exists($csv)) {
	$checkremote=false; // CSV-Datei ist vorhanden, erstmal kein Remote-Check notwendig
	$csvveraltet=false;
	$filetime = date("d.m.Y H:i",filemtime($csv));
	$lokalfiletime = filemtime($csv);
	$yesterday = strtotime("today - ".(int)$tage_bis_csv_datei_alt." days");
	if ($yesterday > $lokalfiletime) {
		$checkremote=true; // CSV ist veraltet, ein Check ist notwendig, ob Remote-Datei verfügbar
		$csvveraltet=true;
		}
	}

// Get-Parameter (Tageswert, Salz und Datum werden aneinandergehängt)
$getparam = sha1($salt.date("Ymd"));
$updatelink = " - <a href=\"".h(basename($_SERVER["SCRIPT_FILENAME"]))."?update=".$getparam."\">UPDATE starten</a>";
if ($update_user==true && $updatefaehig==true) {
	// hier geht es um die Antolin-CSV-Datei bei Westermann
	if ($checkremote==true) {
		// Versuche Remote-Datei lesend zu Öffnen
		$handle = @fopen($url, 'r');
		if ($handle) {
			fclose($handle);
	   	$update=$updatelink; // Remote-Datei vorhanden, biete Update an
			}
		elseif (function_exists('curl_init')) {
			$update=" - Update nicht verf&uuml;gbar unter: ".h($url); // Update wäre notwendig, aber keine Remote-Datei auffindbar
			// alternativ per CURL
			$ch = curl_init($url);
			curl_setopt($ch, CURLOPT_NOBODY, true);
			curl_setopt($ch, CURLOPT_FOLLOWLOCATION, true);
			curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, FALSE);
	  		curl_exec($ch);
	  		$code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
	  		curl_close($ch);
	  		if($code == 200){
				$update=$updatelink; // Remote-Datei vorhanden, biete Update an
				}
			}
		else {
			$update=" - Update nicht verf&uuml;gbar unter: ".h($url); // weder allow_url_fopen noch CURL
			}
		}

	// Update-Anfrage erhalten
	if ( (isset($_GET["update"])) && ($_GET["update"]==$getparam) )  { // Update gewünscht
		if ($csvveraltet==true) { // keine CSV-Datei oder CSV-Datei älter als Vorgabe
			$updateprozess = true;
			}
		}
	}

// Text aus der Antolin-CSV (ISO-8859-1) nach UTF-8 wandeln, utf8_encode() ist ab PHP 8.2 veraltet
function nach_utf8($text) {
	if (function_exists('mb_convert_encoding')) {
		return mb_convert_encoding($text, 'UTF-8', 'ISO-8859-1');
		}
	if (function_exists('iconv')) {
		return iconv('ISO-8859-1', 'UTF-8', $text);
		}
	return utf8_encode($text);
	}

// CSV-Datei von Westermann holen: erst als .neu-Datei, die alte CSV wird nur bei Erfolg ersetzt
function csv_herunterladen($url, $ziel, $mindestzeilen) {
	$neu = $ziel.".neu";
	$ok = false;
	if (function_exists('curl_init')) {
		if ($fp = @fopen($neu, 'w')) {
			$ch = curl_init($url);
			curl_setopt($ch, CURLOPT_FILE, $fp);
			curl_setopt($ch, CURLOPT_FOLLOWLOCATION, true);
			curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, FALSE);
			$ok = curl_exec($ch);
			$code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
			curl_close($ch);
			fclose($fp);
			if ($code <> 200) {
				$ok = false;
				}
			}
		}
	else {
		$ok = @copy($url, $neu);
		}
	// Plausibilität: genug Zeilen in der heruntergeladenen Datei?
	if ($ok && ($fp = @fopen($neu, 'r'))) {
		$zeilen = 0;
		while (fgets($fp) !== false) {
			$zeilen++;
			}
		fclose($fp);
		if ($zeilen > $mindestzeilen) {
			return rename($neu, $ziel);
			}
		}
	@unlink($neu);
	return false;
	}

// credits to fcingolani, thanks for publishing "import_csv_to_sqlite.php", see: https://gist.github.com/fcingolani/5364532
function import_csv_to_pdotable(&$pdo, $csv_path, $options = array())
{
	global $delimiter,$table,$dbtype;
	extract($options);

	// kein Error-handling da gerade geschrieben
	$csv_handle = fopen($csv_path, "r");

	if(! isset($fields)){
		// Feldnamen: nur Buchstaben, Ziffern, - und _ (z.B. "in Antolin seit" -> "inantolinseit", "ISBN-13" -> "isbn-13")
		$fields = array_map(function ($field) {
			return strtolower(preg_replace("/[^A-Z0-9_\-]/i", '', $field));
		}, fgetcsv($csv_handle, 0, $delimiter));
	}

	$create_fields_str = join(', ', array_map(function ($field){
		return "`".$field."` TEXT NULL";
	}, $fields));

	echo "<p><b>Beginne Import der CSV-Daten in die Datenbank...</b></p>";

	// DROP/CREATE vor der Transaktion: MySQL beendet eine laufende Transaktion bei DDL-Befehlen
	$create_table_sql = "DROP TABLE IF EXISTS $table";
	$pdo->exec($create_table_sql);

	$create_table_sql = "CREATE TABLE IF NOT EXISTS $table ($create_fields_str)";
	$pdo->exec($create_table_sql);

	$pdo->beginTransaction();

	$insert_fields_str = join('`, `', $fields);
	$insert_values_str = join(', ', array_fill(0, count($fields),  '?'));
	$insert_sql = "INSERT INTO $table (`".$insert_fields_str."`) VALUES ($insert_values_str)";
	$insert_sth = $pdo->prepare($insert_sql);

	$inserted_rows = 0;
	while (($data = fgetcsv($csv_handle, 0, $delimiter)) !== FALSE) {
		if (count($data) <> count($fields)) {
			continue; // Leerzeile oder kaputte Zeile überspringen
			}
		foreach ($data as $key => $value) {
			$data[$key]=nach_utf8($value);
			}
		$insert_sth->execute(str_replace("'","",str_replace("\"", "", $data)));
		$inserted_rows++;
		if ($inserted_rows % 5000 == 0) {
			echo "Schreibe Datensatz Nr. ".str_pad($inserted_rows, 6, "0", STR_PAD_LEFT)." <br>";
			if (ob_get_level() > 0) {
				ob_flush();
				}
			flush();
			}
	}

	if ($pdo->commit()) {
		echo "<p><b>".$inserted_rows." Datens&auml;tze importiert.</b></p>";
		}
	fclose($csv_handle);

	// Index für die ISBN-Suche
	if ($dbtype=="mysql") {
		$pdo->exec("ALTER TABLE $table ADD INDEX idx_isbn (`isbn`(13)), ADD INDEX idx_isbn13 (`isbn13`(13))");
		}
	else {
		$pdo->exec("CREATE INDEX IF NOT EXISTS idx_".$table."_isbn ON $table (`isbn`)");
		$pdo->exec("CREATE INDEX IF NOT EXISTS idx_".$table."_isbn13 ON $table (`isbn13`)");
		}
	echo "<p><b>Import der CSV-Daten erfolgreich abgeschlossen. Das Skript ist betriebsbereit!</b></p>";
	return $inserted_rows;
	}

// es erfolgt ein Update bzw. der initiale Import der Antolin-Daten
if ($updateprozess==true) {
	set_time_limit(1800); // Sekunden, gilt für Download und Import
	if (csv_herunterladen($url, $csv, $minrows)) {
		echo "<p><b>Antolin-CSV-Datei heruntergeladen.</b></p>";
		$importieren = true;
		}
	else {
		echo "<p><b>Download der Antolin-CSV-Datei von ".h($url)." fehlgeschlagen.</b></p>";
		// mit vorhandener CSV nur importieren, wenn die Tabelle leer/zu klein ist
		$importieren = (file_exists($csv) && ($anzahleintraege < $minrows));
		}
	if ($importieren) {
		$anzahleintraege = import_csv_to_pdotable($pdo, $csv);
		clearstatcache();
		$filetime = date("d.m.Y H:i",filemtime($csv));
		$update = "";
		}
	elseif ($anzahleintraege < $minrows) {
		die("Keine Antolin-Daten vorhanden. Bitte die CSV-Datei manuell unter <i>".h($csv)."</i> ablegen!");
		}
	}

// ISBN in Suchform bringen: nur Ziffern und X, EAN-Zusatzcode (2 oder 5 Stellen hinter der ISBN-13) abschneiden
function isbn_normalisieren($eingabe) {
	$isbn = strtoupper(preg_replace("/[^0-9Xx]/", "", $eingabe));
	if (((strlen($isbn)==15) || (strlen($isbn)==18)) && ((substr($isbn,0,3)=="978") || (substr($isbn,0,3)=="979"))) {
		$isbn = substr($isbn,0,13);
		}
	return $isbn;
	}

// ISBN-10 -> ISBN-13 (immer mit Präfix 978)
function isbn10_zu_isbn13($isbn10) {
	$basis = "978".substr($isbn10,0,9);
	$summe = 0;
	for ($i=0; $i<12; $i++) {
		$summe += $basis[$i] * (($i%2==0) ? 1 : 3);
		}
	return $basis.((10 - ($summe % 10)) % 10);
	}

// ISBN-13 -> ISBN-10 (nur bei Präfix 978 möglich, sonst leer)
function isbn13_zu_isbn10($isbn13) {
	if (substr($isbn13,0,3)<>"978") {
		return "";
		}
	$basis = substr($isbn13,3,9);
	$summe = 0;
	for ($i=0; $i<9; $i++) {
		$summe += $basis[$i] * (10-$i);
		}
	$pruef = (11 - ($summe % 11)) % 11;
	return $basis.(($pruef==10) ? "X" : $pruef);
	}

// ISBN-Scan wurde übertragen
$anzahl=0;
$result=array();
if (isset($_GET["isbn"])) {
	$isbn_eingabe = isbn_normalisieren($_GET["isbn"]);
	$suche10 = $isbn_eingabe;
	$suche13 = $isbn_eingabe;
	if ((strlen($isbn_eingabe)==10) && ctype_digit(substr($isbn_eingabe,0,9))) {
		$suche13 = isbn10_zu_isbn13($isbn_eingabe);
		}
	elseif ((strlen($isbn_eingabe)==13) && ctype_digit($isbn_eingabe) && (isbn13_zu_isbn10($isbn_eingabe)<>"")) {
		$suche10 = isbn13_zu_isbn10($isbn_eingabe);
		}
	// unter 10 Zeichen nicht suchen, sonst passen alle Bücher ohne ISBN
	if (strlen($isbn_eingabe)>=10) {
		$statement = $pdo -> prepare ("SELECT * FROM ".$table." WHERE isbn IN (?, ?) OR isbn13 IN (?, ?);");
		$statement -> execute(array($suche10, $isbn_eingabe, $suche13, $isbn_eingabe));
		$result = $statement -> fetchAll(PDO::FETCH_ASSOC);
		$anzahl = count($result);
		}
	}

?>
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="utf-8">
<style type="text/css">

body {
	font-family: sans-serif;
	font-size: 1.1em;
	background-color: #fafafa;
	margin: 25px;
	cursor: Default;
	}

.ergebnis {
	padding: 15px;
	margin-top: 25px;
	margin-bottom: 75px;
	background-color: #f2f2f2;
	margin-right: 25px;
	border-radius: 25px;
	}

table {
	padding: 5px;
	background-color: #5ff3eb;
	border-spacing: 15px;
	margin-top: 35px;
	margin-right: 25px;
	border-radius: 15px;
	}

th {
	text-align: left;
	vertical-align: top;
	}

td {
	text-align: left;
	vertical-align: top;
	}

.bold {
	font-weight: bold;
	}

.update {
	background-color: #f2f2f2;
	right: 50px;
	position: absolute;
	padding: 15px;
	top: 25px;
	margin-top: 0px;
	margin-bottom: 0px;
	border-radius: 25px;
	}

div {
	padding-bottom: 20px;
	}

input[type="text"] {
	padding: 5px;
	margin: 5px;
	border-width: 1px;
	font-size: 1.3em;
	border-radius: 10px;
	}

button[type="submit"],
button[type="button"] {
	background-color: #5ff3eb;
	font-size: 1.1em;
	border-radius: 10px;
	}

</style>
<title>Antolin-Recherche f&uuml;r B&uuml;chereien</title>
</head>
<body>
<?php
// Datum/Uhrzeit letzter Download der CSV-Datei
echo "<span class=\"update\">Letztes Update der Antolin-Daten am: ".$filetime;
// ggf. Link oder Info zum Quelldaten-Update anbieten
echo ($update_user) ? $update : "";
echo "<br>Anzahl B&uuml;cher-Eintr&auml;ge in der Datenbank: ".(int)$anzahleintraege;
echo "</span>";
?>
<br>
<form id="form" name="suche" method="GET">
<div class="bold">Antolin Recherche per ISBN-Scan</div>
<label title="ISBN-Nummer zur Recherche.&#10;Zugriffstaste: I">
<ins>I</ins>SBN: &nbsp; <input type="text" name="isbn" size="30" minlength="10" maxlength="25" required="required" accesskey="i" autofocus="autofocus" autocomplete="off" placeholder="ISBN 10/13 mit oder ohne Bindestriche" spellcheck="false" onChange="javascript:document.suche.submit();">
</label> &nbsp;
<button type="submit" title="Das Formular absenden">Absenden</button>
</form>
<?php
// Anzeige Suchergebnisse
if (isset($_GET["isbn"])) {
	$isbn_anzeige = h($_GET["isbn"]);
	echo "<div class=\"ergebnis\">";
	if ($anzahl>0) {
		if ($anzahl==1) {
			echo "<span class=\"bold\">Zu diesem Buch (".$isbn_anzeige.") wurde folgender Antolin-Eintrag gefunden:</span>";}
		else {
			echo "<span class=\"bold\">Zu Ihrer Eingabe ".$isbn_anzeige." wurden folgende Antolin-Eintr&auml;ge gefunden:</span>";}
		echo "<table>";
		echo "<tr><th>Autor</th><th>Titel</th><th>Verlag</th><th>f&uuml;r Klasse</th><th>Antolin verf&uuml;gbar seit</th><th>Anzahl gelesen</th><th>ISBN-13</th></tr>";
		foreach ($result as $row) {
			echo "<tr>";
			echo "<td>".h($row["autor"])."</td>";
			echo "<td>".h($row["titel"])."</td>";
			echo "<td>".h($row["verlag"])."</td>";
			echo "<td>".h($row["klasse"])."</td>";
			echo "<td>".h($row["inantolinseit"])."</td>";
			echo "<td>".h($row["wieoftgelesen"])."</td>";
			echo "<td>".h($row["isbn-13"])."</td>";
			echo "</tr>";
			}
		echo "</table>";
		}
	else {
		echo "<span class=\"bold\">Zu Ihrer Eingabe ".$isbn_anzeige." konnte kein Antolin-Eintrag gefunden werden!<p>Allerdings ist erfahrungsgem&auml;&szlig; eine Suche auf <a target=\"new\" href=\"https://antolin.westermann.de/\">https://antolin.westermann.de/</a> nach dem Buchtitel sinnvoll,<br>da bei etlichen B&uuml;chern der ISBN-Eintrag nicht korrekt ist oder das Buch bei z.B. Neuauflage einen anderen ISBN-Eintrag bekommen hat.</p></span>";
		}
	echo "</div>";
	}
?>
</body>
</html>
