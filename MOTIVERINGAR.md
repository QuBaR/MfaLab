# Skriftliga motiveringar för MFA-implementation

## 1. Varför TOTP istället för SMS?
I denna applikation valde jag TOTP framför SMS eftersom TOTP inte är beroende av telefonnummer eller mobilnät och därför ger bättre skydd mot exempelvis SIM-kapning och avlyssning.
TOTP-koder genereras lokalt i en authenticator-app och skickas inte via SMS. TOTP är däremot inte helt skyddat mot phishing, eftersom en angripare kan lura användaren att ange en aktuell kod.
SMS är fortfarande bättre än ingen andra faktor alls, men jag valde TOTP eftersom det ger ett starkare skydd mot flera vanliga attacker.

## 2. Varför 5 försök och 15 minuters låsning?

Jag valde 5 misslyckade försök och 15 minuters låsning som en balans mellan säkerhet och användbarhet. Fem försök ger tillräckligt utrymme för genuina användare som missade sig på lösenordet några gånger, samtidigt som det effektivt stoppar automatiserade brute force-attacker som testar tusentals lösenord per minut. En 15 minuters låsning är tillräckligt lång för att göra automatiska attacker opraktiska (60 försök per dag och konto), men kort nog att legitima användare inte blockeras under hela arbetsdagen. En för hård låsning kan i sig bli ett säkerhetsproblem genom att angripare medvetet kan låsa ut riktiga användare (denial-of-service). Denna konfiguration följer OWASP:s rekommendationer och är också standard i många produktionssystem, vilket gör den välbeprövad och förutsägbar för användarna.

## Sammanfattning

Kombinationen av TOTP och kontolåsning ger flera lager av skydd:

TOTP innebär att ett stulet lösenord normalt inte är tillräckligt för att logga in.
Kontolåsning begränsar upprepade försök att gissa lösenord.
Recovery codes gör det möjligt för användaren att återfå åtkomst om authenticator-enheten förloras, förutsatt att koderna lagras och hanteras säkert.

Tillsammans ger dessa mekanismer ett bättre skydd samtidigt som jag har försökt behålla en rimlig balans mellan säkerhet och användbarhet.

---

