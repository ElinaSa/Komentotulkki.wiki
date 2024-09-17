# Windows-komentotulkki
Windows-järjestelmässä voidaan suorittaa käyttöjärjestelmän komentoja komentotulkin avulla. Komennot muistuttavat pitkälti vanhoja **DOS**-käyttöjärjestelmän (Disk Operating System) komentoja. Tästä syystä puhutaan usein DOS-komennoista.

# PowerShell-tulkki
Nykyisin Windows-käyttöjärjestelmän mukana tulee oma ohjelmointikieli, jonka on tarkoitus korvata vanhempi komentotulkki, josta puuttuvat kunnolliset ohjelmarakenteet, kuten silmukat. PowerShell on tarkoitettu komentojen suorittamisen automatisointiin ja siinä voi halutessaan käyttää varsinaisten PowerShell-komentojen sijaan tutumpia DOS- tai Linux-komentoja.

| CMD / DOS | Powershell | Linux (/ Unix)| Tarkoitus |
|---|---|---|---|
md | md | mkdir| Luo uuden hakemiston esim. `md libraries`
cd | Set-Location | cd | Vaihtaa hakemistoa, esim. `cd C:\Users\Adm` `.` on nykyinen hakemisto, `..` on ylemmän tason hakemisto.


