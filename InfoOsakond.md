* Uus veeb lahendatud Jekyll abil ning majutatud GitHubis
* Sihtgrupipõhine (eraisik, ettevõte, haridusasutus) uudiskiri lahendatud MailChimp abil.
* Avalik jututuba #alvatal @ Freenode IRC mis on sillatud kokku Vaba Tarkvara Klubi Skype jututoaga (sild alati ei toimi...)
* Asutusesisene ent avalik e-postiloend vabatarkvara@googlegroups.com ning selle arhiiv https://groups.google.com/forum/#!forum/vabatarkvara, liitumiseks kiri vabatarkvara+subscribe@googlegroups.com

Teha:
* Leida asjalik reaalajasuhtlusvahend koos heli ja videoülekande võimekusega (WebRTC?)
* Täiendada Pingviini vikit asjaliku sisuga ning viidata sinna, näiteks kinnitatud toega riistvara mille kohta saab infot Tallinna Haridusameti piloodis kokku korjatud kogemusest

### Ideed by Edmund
Alvatali serverisse võiks tekitada sellise WebRTC-põhise suhtluse, mis hoiaks vestluste logisid, võimaldaks etteantud asukohta salvestada (kasvõi kohalikku masinasse, veebi ehk ka) ja toetaks videokonverentsi koos töölaua jagamisega. Vahendid ja funktsionaalsus on selleks väidetavalt olemas - http://www.webrtc.org/reference  
Siis on üks kindel aadress (nt _info.alvatal.ee_), mille kaudu suhelda saab. Piisaks vast ühest instantsist kus siis erinevaid kanaleid luua saab (juhatus, liikmed, erinevad projektid, Vaba Tarkvara Klubi, Estobuntu kanal, Pingviin.org kanal vms).

Võimalikke reaalaja suhtlusvahendeid
* WebRTC-põhised:
  - [VLine](https://vline.com/)
  - [appear.in](https://appear.in/)
  - [talky.io](https://talky.io/)
  - [tawk.com](https://tawk.com/)
  - [meet.jit.si](https://meet.jit.si/) (vaid Chrome, Chromium, Opera)
  - [rabb.it](https://rabb.it/) - üks huvitavamaid lahendusi veebipõhiseks koostööks... (Mac OS'i baasil)
  - [Firefox Hello](https://www.mozilla.org/et/firefox/hello/)
  - [bistri.com](https://bistri.com/)
  - [Twelephone](https://twitter.com/twelephone) - vaid Twitteri keskkonnas
  - [Facebook Messenger](http://askubuntu.com/questions/531668/ubuntu-14-04-lts-supports-facebook-messenger-how-to-install-facebook-messe)
* [Blink](http://icanblink.com/) - väga hea heliga ja seda saab ka salvestada, videot ei ole (Sip2Sip kontot saab nt Androidis [CSipSimple'iga](https://play.google.com/store/apps/details?id=com.csipsimple)'iga kasutada)
* [Google Hangout](https://plus.google.com/hangouts/active)
* [Jitsi](https://jitsi.org/) - [FOSDEM 2015](https://fosdem.org/2015/) raames tuli uus versioon välja...
* [Linphone](http://www.linphone.org/) (SIP'i klient), saab ka heli salvestada
* [Tox](https://tox.im/) - soovitavalt qtox

### Tox
[Binaarid](https://wiki.tox.im/Binaries) | [Klientide võrdlus](https://wiki.tox.im/Clients#Features)  
Saab teha vestlusgruppe, faile vahetada, toimib heli- ja videovestlus.  
Esimesel käivitamisel tekitab ID, mis salvestub `~/.config/tox/` kausta - seda kausta tuleb siis pilveketta kaudu näiteks varundada, et säiliks sama ID ja sõprade nimekiri.  

Debian, Ubuntu paigaldus:  
`sudo apt-key del 0C2E03A0 && sudo sh -c 'echo "deb https://repo.tox.im/ nightly main" > /etc/apt/sources.list.d/tox.list' && wget -qO - https://repo.tox.im/pubkey.gpg | sudo apt-key add - && sudo apt-get update && sudo apt-get -y install apt-transport-https qtox && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

### Blink
[Varamud Debianile, Ubuntule](http://projects.ag-projects.com/projects/documentation/wiki/Repositories)  
Konto tekitamine käib peale paigaldamist programmi kasutajaliidese kaudu. Võimaldab ka heli salvestada. Seaded asuvad `~/.config/AG Projects/`  

Ubuntu 14.04 LTS jaoks paigaldus:  
`wget -qO - http://download.ag-projects.com/agp-debian-gpg.key | sudo apt-key add - && sudo sh -c 'echo "deb http://ag-projects.com/ubuntu trusty main" > /etc/apt/sources.list.d/blink.list && sudo apt-get update && sudo apt-get -y install blink && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`