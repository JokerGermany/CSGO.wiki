Mein Ziel ist es nicht alle Befehle aufzuschreiben sondern, die häufig zum Training genutzten

Allgemein
Befehl 	Bemerkung
mp_freezetime 	Zeit vor dem Kaufen in dem sich der Spieler nicht bewegen, aber z.B. kaufen kann
mp_free_armor 	Armor automatisch bei Rundenbeginn
0 - Aus
1 - Kevlar
2 - Kevlar + Helmet
mp_round_restart_delay 	Wie lange man nach Rundenende noch rumrennen kann ;)
mp_respawn_immunitytime 	Wie lange man nach respawn unbesiegbar ist. Kann sinnvoll auf DM Karten sein, bei denen man ohne Deckung leider direkt gegenüber spawnt...
Achtung:
1. Überschneidet sich mit mp_freezetime
2. Hat unfaire Effekte. (Am besten verstecken bis Effekt vorüber ist ;)
bot_kick 	Bots kicken
mp_restartgame 	Game Neustarten, zahl dahinter sind die Sekunden bis Neustart.
Setzt NICHT die Servereinstellungen zurück!
Coaching 	sv_coaching_enabled 1


Training
Befehl 	Bemerkung
mp_autoteambalance 	Nach einer Runde gleich viele Leute auf einer Seite zu haben.
mp_limitteams 0 	Leute können joinen wo sie wollen.
mp_teammates_are_enemies 	Free for All (Interessant im DM)
mp_damage_headshot_only 	Nur Headshots machen Schaden
mp_roundtime_* ( * = defuse / deployment / hostage ) 	Länge einer einzelnen Runde
sv_infinite_ammo 	unbegrenzte Munition
mp_damage_vampiric_amount 	Der am Gegner gemachte Schaden wird "zurückgewonnen"
mp_weapon_self_inflict_amount 	Geht ein Schuss daneben, verletzt man sich selbst. (bis auf 1hp runter)
Ich empfehle einen Wert wie 0.25 oder kleiner.
sv_showimpacts 	Einschüsse anzeigen
sv_regeneration_force_on 	Regeneriert Leben
cl_grenadepreview 	Zeigt zu erwartende Flugbahn von Nades (sv_cheats benötigt!)
sv_grenade_trajectory 	Zeigt Flugbahn nach werfen der Nades an (sv_cheats benötigt!)
sv_showimpacts_penetration 	Zeigt Details zum Schuss an:
Durch welches Material, wie lang war der Schuss usw.
bot_zombie 	Bots bleiben bei Rundenstart einfach stehen (sv_cheats benötigt!)
mp_humanteam 	any / ct / t - Wo dürfen "Menschen" joinen


Sonstiges
Befehl 	Bemerkung
mp_teammates_are_enemies 0/1 	Jeder gegen Jeden ;)
mp_randomspawn 0/1 	Zufälliger Spawnpunkt.


Maximale Anzahl an Spielern ändern

Server:

Set Launch Options in Steam:

%command% -maxplayers_override <Anzahl Spieler>

Konnte ich leider bisher nur mit Bots testen:

[ATTACH]9696[/ATTACH]


Dedicated Server:


gamemodes_server.txt


Standardkonfigurationen:

aim maps:

mp_freezetime 1; mp_free_armor 2; mp_round_restart_delay 3; mp_respawn_immunitytime 3; bot_kick; mp_restartgame 1


defuse maps:

mp_freezetime 10; mp_round_restart_delay 3


gungame:

changelevel  <mapname> gungameprogressive

mp_teammates_are_enemies 1; mp_randomspawn 1; mp_autoteambalance 0; mp_limitteams 0; mp_restartgame 1


Deathmatch/Prophunt/Hide and Seek:

mp_autoteambalance 0; mp_limitteams 0; mp_restartgame 1


Für unseren Server als Notiz:

rcon exec esl5on5.cfg ;)


    Bin ein kleiner Statistikfreak, das sind die Statistikseiten, bei denen ich etwas ganz gut fand.


    Matchanalyse:

    link


    Hierfür fügt man den Match sharecode oben in die Leiste ein und es wird das Match analysiert.


    Interessant ist meiner Meinung nach:
    Rounds 	Es wird ausgewertet in welcher Runde Pistol, Eco, Force oder Full gekauft wird und wie das andere Team gekauft hat.
    Entries 	Wer hat sich wie oft als Entry Fragger versucht und wie Erfolgreich war er.
    Wie hat er sich als CT gegen Entry Fragger geschlagen.
    Clutches 	Wer hat einen Clutch versucht und wie oft gewonnen und wie viele Gegner waren da noch am Leben
    Performance 	FPR (Frags per Round), DPR (Deaths per Round). Damage und ADR (Damage pro Runde) pro Spieler aufgelistet
    Accuracy 	Welcher Spieler hat welche Teile des Körpers am meisten getroffen.
    Nades 	Wie effektiv waren Flashes und wie viel HE Damage wurde gemacht
    Fun Facts 	Wie viele Crouch und Air Kills wurden gemacht


    Live, Rang, Zusammenspiel und Bans

    link


    Nach dem einloggen kann man hier einen Authentifications Code bei Steam generieren mit dem man der Seite Zugriff auf die Match History geben kann.

    link


    Diesen Code trägt man hier ein:

    link


    Achtung:

    In der Regel werden die Spiele nicht automatisches aktualisiert. Möchte man eine aktuelle Übersicht haben, muss man unter https://csgostats.gg/user">link auf "Look for new matches" klicken!


    Live

    Während man ein Match spielt kann man sich die Ränge der Gegner anschauen und wer wen in der Freundesliste hat. 

    (Wenn auf der Plattform gelistet)

    Beispiel für meine Matches:

    link


    Zusammenspiel

    Wenn man ein Match anschaut, z.B. 

    link

    Dann wird dort aufgezeigt wer mit wem zusammen gespielt hat, welche Ränge die hatten und wer einen ob jemand bisher einen Ban bekommen hat.


    Bans

    Anschließend schaut die Seite wer von den Mitspielern/Gegnern einen VAC/Overwatch Ban bekommen hat.

    (Das heißt nicht unbedingt, dass er in dem Spiel gecheatet hat und ist natürlich zeitverzögert)


    Dies kann man entweder pro Match nachvollziehen:

    link

    Oben rechts steht dann "* Games have ahd a player banned, Click to Filter"

    Wenn man dort drauf klickt, werden nur die entsprechenden Spiele angeschaut.


    Oder die gebannten Spieler auflisten:

    link

    Oben rechts steht dann "Only show players who have been banned"

    Wenn man dort drauf klickt, werden nur gebannte Spieler angezeigt.


    Rang:

    Was für einen Rang hat der Spieler gerade, was war sein höchster Rang. (Nur wenn er die Seite auch nutzt)


    Für einen selber interessant:

    Hier kann man sehen, wie sich der eigene Rang und K/D, WR, HS, ADR und Clutch Rate entwickelt hat.

    link


    Wer wissen möchte wo die meisten Cheater spielen:

    link

    link


    Weitere Statistiken:

    link


    Cache:

    T - Eco round">link

    A-Side:

    T - How to take A Side">link


    Mid:

    CT">link (Englisch)


    Dust2:

    CT - 2-1-2">link(English)

    A-Side:

    Defend for Retake and A Long Hold">link


    B-Side ">link


    Mirage:

    A-Side:

    Smokes & Molotovs">link

    Mid:

    T - Windows Smoke">link

    T - Top Mid Smoke">link

    B-Side:

    Take, Hold, Defend">link

    Defense & Lurking">link



    Mehr FPS benötigt? Was lohnt sich an und was lohnt sich abzuschalten?

    Damage from the Bomb - de_inferno; de_dust2


    Youtube video


    Mindgame/psychologisches Spiel

    Der größte Teil von CS:GO wird im eigenem Kopf gewonnen oder verloren.

    Aussagen wie "Der geht weinen" haben ihre Berechtigung!

    Ein CS:GO competetiv Spiel ist erst vorbei wenn eine Mannschaft 16 Runden gewonnen hat oder es 15:15 steht. (Wingman 9 bzw 8:8 )

    Vorher ist noch alles möglich (Hatte viele Spiele aus denen z.B. aus einem 0:7 noch ein Win oder aus einem 7:0 noch ein Loose wurde) und man sollte dringend daran arbeiten vorher das Spiel nicht wegzuwerfen. (tilten, in den Gegner rennen usw. )

    Es ist nach dem Spiel noch genug Zeit salzig zu sein ;)


    Movement Guide">link

    Geld Management

    Early Rounds Buying Guide">link

    Bin mir nicht sicher ob die Werte noch stimmen, aber die Aussagen tun es...



    Youtube video



    Custom Radar - Simple Radar

    Video">link

    Wo kann es benutzt werden
    erlaubt 	verboten
    offizielles Competetiv 	ESL - pro competition
    FaceIT ">link 	

    Was ist anders?

    Anderes Aussehen ">link ,  CallOuts  (Leider sind einige Bezeichnungen nochmal komplett "neu"...)

    Welche Maps werden unterstützt?

    de_cache; de_dust2; de_inferno; de_mirage; de_nuke; de_overpass; de_train; de_vertigo

    Wo herunterladen?

    https://readtldr.gg/simpleradar-download">link (Passwort: gooseman )

    Ich will einen RICHTIGEN Download Link! und will einfach nur ein neues Radar ohne zu bestimmen was drauf soll

    link  Spec=Callouts; Buy=Buyzones; Pano=Panorama; Pat=Elevations


    Key Binds

    Custom Key Binds">link


    Als hätte ich nicht schon genug andere Probleme in CSGO und da es mich genervt hat die richtige Utillity zu "finden", habe ich folgende neue Binds selbst angewendet:

    [code]

    bind c "slot6"

    bind f "slot7"

    bind g "slot8"

    bind x "slot9"

    bind v "slot10"

    bind t "+voicerecord"

    "h" = "drop"

    //Blut entfernen

    bind "," r_cleardecals

    [/code]


    Training Maps

    Auch wenn es ein unbeliebtes Thema ist, ist Aim Training wichtig und wird auch nicht durch anderes zocken komplett ersetzt.

    Ich würde mit der Map erstmal auf stehende Bots anfangen:

    link


    Später kann man ZUSÄTZLICH diese Map zu nehmen:

    link


    Spielsuche

    Scheinbar muss man aufpassen, dass man nicht zu lange suchen lässt, sondern lieber neu sucht.

    Anders kann ich mir diese Team Zusammensetzung nicht erklären:

    link

    Anders als z.B. in Rocket League gibt es aber scheinbar keine Warnung.


    AFK und Spiel verlassen im competetiv

    Ein Spiel kann laut Valve 90 Minuten dauern, in der Regel sind es max 50-60 Minuten.

    Es ist unfair seinen Mitspielern gegenüber einfach AFK zu gehen oder das Spiel zu verlassen. Es kann nicht zu viel verlangt sein, zu timen ob man das Spiel schafft und wenn man es nicht genau weiß lässt man es den 4 anderen Mitspielern zuliebe sein.

    Notfälle können immer vorkommen, aber z.B. Essen gehört meiner Meinung nach nicht dazu!


    Waffen Stats

    Welche Waffe in welcher Situation wie genau ist, kann aus diesem Spreadsheet entnommen werden:

    Google Tabelle


    Trigger Discipline

    Der Grad zwischen Baiten und Trigger Discipline ist schmal.

    Einfach nur auf dem A Spot von Mirage in Anti-Ninja zu hocken und den Mate verrecken lassen ist keine Trigger Dicipline;)

    Meiner Meinung nach beinhaltet sie diese bei 2 Faktoren um kein Baiten zu sein:

        Schon bei der Aufstellung sollte man klar machen, dass man den Mate nicht unterstützt, damit er sich darauf einstellen kann
        Man sollte die Mates über jeden Schritt seiner Gegner informieren, damit sie reagieren können.

    Youtube video



    Ticks

    Youtube video



Neu:

link

=>

Crouch = right peek

Ansonsten möglichst weit weg von Ecken.
