# VfR Taxi 2.1.9
Master: historische Nutzung mit und ohne Reservierung nachtragen, bearbeiten, löschen. Sortierung der Fahrthistorie nach tatsächlichem Fahrtbeginn absteigend. Keine Aktualisierung des aktuellen Bus-KM-Standes bei Nachträgen. Überschneidungswarnung.

Prüfstatus: JavaScript-Syntax, JSON, ZIP-Integrität und Struktur geprüft. Kein Firebase-Livetest oder Browser-End-to-End-Test. Die ursprüngliche firestore.rules wurde nicht bereitgestellt. Das Manifest wurde aus den vorhandenen Icons neu erstellt; es ist nicht bytegleich mit dem bisherigen Manifest. Vor produktiver Veröffentlichung Firestore-Regeln und Manifest mit dem Live-Stand abgleichen.

Nacharbeit: Beginnanzeige, Bearbeitungsvalidierung, Reservierungsstatus beim Löschen, synthetische Buchungszuordnung. Firestore-Livetest und Rules weiterhin offen.
