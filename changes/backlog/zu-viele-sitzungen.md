---
effort: S
value: L
---

# Zu viele Sitzungen legen den Server lahm

Jeder kann ohne Anmeldung Sitzungen anlegen (`POST /api/session`), und die App
begrenzt die Anzahl nicht. Es gibt nur 10.000 vierstellige Codes. Sind alle
vergeben, findet `uniqueCode()` in `src/lib/store.ts` (Zeile 41–45) keinen
freien Code mehr, und die `while`-Schleife endet nie.

Die App läuft in einem einzigen Node-Prozess. Die Schleife blockiert ihn, und
alle Monitore in allen laufenden Trainings bekommen keine Änderungen mehr.

Sitzungen verfallen erst nach einer Stunde ohne Aktivität (`MAX_IDLE_MS`,
Zeile 36). Es reicht also, innerhalb von etwa einer Stunde 10.000 Sitzungen
anzulegen.

Aufgefallen beim Review der Dependency-Upgrades im Dezember 2026. Ein Test
direkt am Store hat die Endlosschleife bestätigt. Über HTTP wurde es nicht
ausprobiert, und ob der Proxy auf dem Server Anfragen begrenzt, ist nicht
geprüft.
