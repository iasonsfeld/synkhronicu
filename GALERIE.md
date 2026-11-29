# sv in der galerie

## rechner
- ein rechner mit aktuellem chrome, dauerhaft am strom und im netz
- energiesparen aus: bildschirm und rechner gehen nie schlafen

## start im vollbild (chrome kiosk)
mac:
    open -a "Google Chrome" --args --kiosk --noerrdialogs --disable-session-crashed-bubble https://synkhron.icu/

windows (verknüpfung):
    chrome.exe --kiosk --noerrdialogs --disable-session-crashed-bubble https://synkhron.icu/

diesen befehl als autostart eintragen, damit nach stromausfall alles von selbst wiederkommt.
kiosk beenden: alt+f4 (windows) oder cmd+q (mac).

## was die seite selbst tut
- hält den bildschirm wach
- startet neu, wenn die grafik ausfällt, das bild stehen bleibt oder viele fehler kommen
- startet jede nacht um 4 uhr einmal neu
- verbindet sich nach netzausfall von selbst wieder

## ohne steuerung
ist niemand verbunden, ist das bild still oder läuft generativ — das legt der admin fest (F7).
