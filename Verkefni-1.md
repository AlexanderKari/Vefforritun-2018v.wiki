1. Hvað er Ubuntu Server? Útskýrðu með eigin orðum?: Ubuntu server er opið stýrikerfi fyrir tölvur. Ubuntu er linux byggt á debian arkitektúr og það er venjulega keyrt á tölvum hjá notendum og það er líka frægt að vera á net serverum, venjulega keyrt á Ubuntu Server enterprise-class, með framúrskarandi eiginleika. þetta er mjög þæginlegt stýrikerfi til að fikta í.


2. Apache eða Nginx vefþjónn (http server)? Hvað gera þeir? Hver er munurinn á þeim?  Apache server og NGINX eru tveir vinsælustu open source netþjónar sem bjóða uppá internetið í dag. Apache hefur verið vinsælasti vefþjónn á internetinu siðan 1996, Apache er oftast notaður af Administrators fyrir sveigjanleika, kraft og útbreiddan stuðning.
Nginx hefur stækkað í vinsæld siðan það kom út vegna þess að hún notar léttan auðlind. Nginx er oftast notað af Administrators fyrir auðlindanýtni og svörun undir álagi.

3.Eftirfarandi application servers (ásamt fleirum) er hægt að nota fyrir python á server. Berðu
þá saman (kosti og galla) og útskýrðu nánar tilgang þeirra.

a. Common Gateway Interface (CGI): Helstu kostir CGI Kerfis er einfaldleiki þess. Þróun á server side er skýr og 
   processing model er einfalt og áreiðanlegt.
   Helstu gallar CGI kerfis er

b. mod_python er Apache HTTP Server module sem samtengir Python tungumálið við Server. Það er ætlað að veita Python 
   language binding fyrir Apache HTTP Server.

c. FastCgi and SCGI: FastCGI og SCGI eru protocol til að miðla slíkum netþjónum; SCGI (Simple CGI) er valkostur við 
   FastCGI sem protocol er svolítið auðveldara að framkvæma.

d. mod_wsgi er Apache HTTP Server module af Graham Dumpleton sem veitir WSGI compliant interface fyrir hýsingu Python 
   based web application undir Apache

e. Gunicorn eða Green Unicon er Python Web Server Gateway Interface HTTP server. það er pre-fork worker model, afhent frá 
   Ruby´s Unicorn project.
                 
f. uWSGI er hugbúnaðar forrit sem stefnir að því að þróa full stack fyrir uppsetningu á hosting services. það er nefnt 
   eftir Web Server Gateway interface sem var fyrsta plugin sen studd var af verkefninu.