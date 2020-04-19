Die Datei <code>HamNewInfo.ini</code> ist die Konfigurationsdatei des Programms **HamNewInfo**.
Der Aufbau: (Beispiel)
```batch
[Einstellungen]
Hamster=E:\internet\hamster\

[User]
Account=Admin
From=post@mail.hamster
To=postmaster@mail.hamster
FQDN=mail.hamster
Index=0 
```
### Aufbau der ini-Datei:

| Sektion         | Eintrag | Wert                 |
| --------------- | ------- | -------------------- |
| [Einstellungen] | Hamster | E:\internet\hamster\ |

Der Pfad zum Programm "Hamster" wird nun hier festgelegt. Dabei muß am Ende das Zeichen "\\" stehen.  

| Sektion         | Eintrag | Wert                 |
| --------------- | ------- | -------------------- |
| [User] | Account | Admin |

Account-Name unter Hamster. Dieser entspricht den Verzeichnis: `Laufwerk:/<Hamsterpfad>/Mails/<Account>`  
Wird als Account der Wert "Mail.Out" eingestellt, so kann Hamster diese Nachricht auch an andere Mailsserver zustellen.  
Alle erforderlichen Header werden automatisch erstellt. Nur sollte in der INI-Datei die Einträge "From" und "To" gültige EMailadressen vorhanden sein.

| Sektion         | Eintrag | Wert                 |
| --------------- | ------- | -------------------- |
| [User] | From | post@mail.hamster |

Die Absenderadresse wird festgelegt. Diese wird in der E-Mail im Header "FROM" eingetragen.  
Bitte hier nur die EMailadresse angeben.  

| Sektion         | Eintrag | Wert                 |
| --------------- | ------- | -------------------- |
| [User] | To | postmaster@mail.hamster |

Hier steht der Empfänger der Info-EMail. 
Auch hier ist nur die EMailadresse anzugeben.

| Sektion         | Eintrag | Wert                 |
| --------------- | ------- | -------------------- |
| [User] | FQDN | mail.hamster |

Die [FQDN](https://de.wikipedia.org/wiki/Domain_(Internet)#Fully_Qualified_Domain_Name_(FQDN)) zur Generierung einer Message-ID.  

| Sektion         | Eintrag | Wert                 |
| --------------- | ------- | -------------------- |
| [User] | Index | 0 |

**Eintrag nicht ändern!** Dieser Zähler wird zur Erstellung des Dateinamens der Infomail benötigt.
