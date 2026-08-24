# Skriftliga motiveringar för MFA-implementation

## 1. Varför TOTP istället för SMS?

I denna applikation valde jag TOTP (Time-based One-Time Password) framför SMS av flera säkerhetsskäl. TOTP är resistent mot SIM-kapning, där en angripare kan överta ett telefonnummer genom social engineering mot mobiloperatören. SMS kan också avlyssnas via SS7-protokollets sårbarheter eller fångas upp av phishing-proxyer som MITM-attackerar inloggningsflödet i realtid. TOTP-hemligheten lagras istället lokalt i authenticator-appen och genererar koder offline, vilket gör den immun mot avlyssning under överföring. Även om SMS är bättre än ingen andra faktor alls, ger TOTP betydligt starkare skydd mot moderna attackvektorer som riktar sig specifikt mot mobilnät och teleoperatörer.

## 2. Varför 5 försök och 15 minuters låsning?

Jag valde 5 misslyckade försök och 15 minuters låsning som en balans mellan säkerhet och användbarhet. Fem försök ger tillräckligt utrymme för genuina användare som missade sig på lösenordet några gånger, samtidigt som det effektivt stoppar automatiserade brute force-attacker som testar tusentals lösenord per minut. En 15 minuters låsning är tillräckligt lång för att göra automatiska attacker opraktiska (60 försök per dag och konto), men kort nog att legitima användare inte blockeras under hela arbetsdagen. En för hård låsning kan i sig bli ett säkerhetsproblem genom att angripare medvetet kan låsa ut riktiga användare (denial-of-service). Denna konfiguration följer OWASP:s rekommendationer och är också standard i många produktionssystem, vilket gör den välbeprövad och förutsägbar för användarna.

## Sammanfattning

Kombinationen av TOTP och kontolåsning skapar ett robust försvar mot moderna hot:

- **TOTP** skyddar mot kapning av lösenord (phishing, dataintrång, brute force)
- **Kontolåsning** skyddar mot systematiska försök att gissa lösenord
- **Recovery codes** ger en säker nödfallslösning om authenticator-enheten går förlorad

Tillsammans skapar dessa lager ett system som är både säkert och användbart.

---

## Referenser

- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
- [NIST SP 800-63B: Authentication and Lifecycle Management](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [Microsoft: Multi-factor authentication in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/mfa)
