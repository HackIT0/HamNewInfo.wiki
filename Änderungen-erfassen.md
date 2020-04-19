Nachdem nun alle Übertragungen an E-Mails und Newsgruppen erledigt sind, muß das Programm "HamNewInfo" erneut aufgerufen werden. 
Nun wird der aktuelle Status erfasst und mit den gespeicherten Status ein Vergleich gemacht. Hierbei wird ein neuer Status mit den Veränderungen als Datei in das Accounterverzeichnis des in der <code>HamNewInfo.ini</code> unter:  

```batch
.-- [ HamNewInfo.ini ]-----------------------------------------------.
|  [User]                                                            |
|  Account=Admin                                                     |
`--------------------------------------------------------------------'
```
abgelgten Namen gespeichert. In diesen gezeigten Beispiel (Ausschnitt aus der Hamnewinfo.ini) aus der INI-Datei würde die Infonachricht unter <code>E:\internet\hamster\Admin\<Name>.msg</code> abgespeichert.  
  
Der Aufruf:  
 
<code>HamNewInfo.exe /end</code>
   
In einen Hamster-Skript:

<code>execute( "E:\internet\hamster\tools\HamNewInfo.exe /end", "", 0, false ) </code>
     

