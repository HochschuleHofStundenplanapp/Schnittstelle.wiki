# [Doku noch nicht ganz fertig!]

## Für Push Benachrichtigungen registrieren  
(funktioniert im Moment noch nicht ganz, aber wenn dann so:)  
Dazu muss an folgende URL  
https://app.hof-university.de/soap/fcm_register_user.php  
folgendes per POST-Methode geschickt werden:
- der Token des Gerätes mit dem Key "fcm_token"
- eine JSON mit den SplusName's der Vorlesungen für die man Benachrichtigungen erhalten möchte im folgenden Format:  
        `["vorlesung_id" : "splusname"]`  
z.B.:  
    
        [
            {"vorlesung_id":"NET§prill_1%48044 $ 2"},
            {"vorlesung_id":"Restful§abach_2%48144 $ 2"},  
            {"vorlesung_id":"Swift3§pstöhr_2%48039 $ 2"},  
            {"vorlesung_id":"MoGr§aheda_2%48177 $ 2"},  
            {"vorlesung_id":"UED_Inf§igünther_2%48176 $ 2"},  
        ] 
    
Zu beachten ist das dabei die alten registrierten SplusName's überschrieben werden  
  
  
Vollständiges Beispiel für die Daten die per POST an den OutputStreamWriter der URLConnection geschickt werden müssen:  
    `fcm_token=f9WdRLujBOY%3AFPA91bEXA9CLTa26MmxJwO50L7-JDuaRqasfX9BORh1h9KYs9tHmQitBe1JwxE3lK0jompCohEmGUh_mSYeI1KBBpidva2GFHR-3CBcVPJZrIbkNxYJSpkmbAA5chu963YMgwz06yEFd&vorlesung_id=%5B%7B%22vorlesung_id%22%3A%22GdMT%C2%A7jbodky_1%2548926+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22SpuG%C2%A7schwab%2547376+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22NET%C2%A7prill_1%2548044+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22GdMT%C2%A7jbodky_1%2549151+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22GdMT%C2%A7jbodky_1%2549149+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22Restful%C2%A7abach_2%2548144+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22Swift3%C2%A7pst%C3%B6hr_2%2548039+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22MoGr%C2%A7aheda_2%2548177+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22Swift3%C2%A7pst%C3%B6hr_2%2548040+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22NET%C2%A7prill_1%2548043+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22RfNJ%C2%A7vignat_1%2549179+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22WebTuM%C2%A7Kast%2548042+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22UED_Inf%C2%A7ig%C3%BCnther_2%2548176+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22GdMT%C2%A7jbodky_1%2549150+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22UED_Inf%C2%A7ig%C3%BCnther_2%2548175+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22Restful%C2%A7abach_2%2548145+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22WebTuM%C2%A7Kast%2548041+%24+2%22%7D%2C%7B%22vorlesung_id%22%3A%22MoGr%C2%A7aheda_2%2548178+%24+2%22%7D%5D`

## Von Benachrichtigungen abmelden
Dazu muss an folgende URL  
https://app.hof-university.de/soap/fcm_register_user.php  
folgendes per POST-Methode geschickt werden:
- der Token des Gerätes mit dem Key "fcm_token"
- ein leeres Array