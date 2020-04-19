Bevor ein Hamsterscript die neuen EMails und Newsgruppen abholt, sollte der aktuelle Status (Anzahl an EMails pro Account und
Anzahl der Nachrichten in den einzelnen Newsgruppen) ermittelt werden.

Hierzu ruft man das Programm "HamNewInfo" über die Kommandozeile mit den Start-Befehl auf:

<code>HamNewInfo.exe /start</code>  

In einen Hamster-Skript:
     
<code>execute( "E:\internet\hamster\tools\HamNewInfo.exe /start", "", 0, false )</code>  
     
Hierbei werden die Einstellungen in der HamNewInfo.ini ausgelesen.  
Genauer gesagt der Pfad, zum Hamsterverzeichnis wird ausgelesen.  

```batch
.-- [ HamNewInfo.ini ]-----------------------------------------------.
|  [Einstellungen]                                                   |
|  Hamster=E:\internet\hamster\                                      |
`--------------------------------------------------------------------'
```
Nun werden die Benutzer unter Hamster erfasst und deren Emails in der Datei "<code>mail.dat</code>"  
(Im Programmverzeichnis von HamNewInfo) abgespeichert.  
Bei den Newsgruppen werden auch erfasst und die Anzahl der News in der Datei "<code>news.dat</code>" gespeichert.  