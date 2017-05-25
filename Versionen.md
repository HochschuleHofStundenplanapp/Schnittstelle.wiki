# 3.4 (auf app.hof-university.de)
- Die Information sp wird nun mit übergeben.   
  Sie beinhaltet "-" wenn keiner vorhanden ist und z.B. "SP (MB)" wenn ein SP vorhanden ist.  

# 3.3 (auf app.hof-university.de)
- bei folgenden Methoden wird nun anstatt der ID's der Vorlesungen, nun der splusname der Vorlesungen mit übergeben:
  - getSchedule() (optionaler 4.ter Parameter)
  - getMySchedule()
  - getMergedSchedule() (optionaler 4.ter Parameter)
  - getChanges() (optionaler 4.ter Parameter)
- "type" beinhaltet nun Kürzel wie "FWPM", "AWPM" usw. Die vorherige Information von "type" (meistens einfach nur "Vorlesung"), heißt nun "style"
- Außerdem besteht die Möglichkeit sich für Push-Benachrichtigungen per FCM (Firebase Cloud Messaging) zu registrieren.

# 3.2 (auf www.hof-university.de)
- Bei getMySchedule werden nun auch Comment mit übergeben
- Bei getChanges kann man nun auch eine Anfrage stellen mit nur ID's um für die ID's die Änderungen zu bekommen
- Fix das man auch Änderungen für das kommende Jahr bekommt