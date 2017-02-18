[Aktuell noch nicht ganz fertig!]

# Für Push Benachrichtigungen registrieren
Dazu muss an folgende URL  
https://app.hof-university.de/soap/fcm_register_user.php  
folgendes per POST-Methode geschickt werden:
- der Token des Gerätes
- eine JSON mit den SplusName's der Vorlesungen für die man Benachrichtigungen erhalten möchte im folgenden Format:
["vorlesung_id" : "splusname"]  
z.B.:  
    [  
        {"vorlesung_id":"NET§prill_1%48044 $ 2"},  
        {"vorlesung_id":"Restful§abach_2%48144 $ 2"},  
        {"vorlesung_id":"Swift3§pstöhr_2%48039 $ 2"},  
        {"vorlesung_id":"MoGr§aheda_2%48177 $ 2"},  
        {"vorlesung_id":"UED_Inf§igünther_2%48176 $ 2"},  
    ]