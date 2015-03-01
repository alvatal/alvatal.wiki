* [Distro valik](https://github.com/alvatal/vabavaratalgud/wiki/DistroValik)
* [Linuxi paigaldamine talgutel](https://github.com/alvatal/vabavaratalgud/wiki/LinuxiPaigaldamineTalgutel)
* [GPT-probleem](https://github.com/alvatal/vabavaratalgud/wiki/GPT-probleem)
* [Esimene uuendamine](https://github.com/alvatal/vabavaratalgud/wiki/Esimene-uuendamine)
* [Vanade tuumade eemaldamine (Ubuntu, Debian)](https://github.com/alvatal/vabavaratalgud/wiki/Vanade-tuumade-eemaldamine-%28Ubuntu,-Debian%29)
* [ID-kaarditarkvara Ubuntule ja selle sugulastele](https://github.com/alvatal/vabavaratalgud/wiki/ID-kaarditarkvara-Ubuntule-ja-selle-sugulastele)
* [Netipulk](https://github.com/alvatal/vabavaratalgud/wiki/Netipulk)
* [Ikoonid Ubuntu töölauale](https://github.com/alvatal/vabavaratalgud/wiki/Ikoonid-Ubuntu-t%C3%B6%C3%B6lauale)
* [Privaatsuse taastamine Ubuntus (Fixubuntu)](https://github.com/alvatal/vabavaratalgud/wiki/Fixubuntu)
* [Monitori resolutsioon ja sageduse muutmine](http://viki.pingviin.org/Monitori_resolutsiooni_ja_sageduse_muutmine)
* [Graafikakaardi tarkvara](https://github.com/alvatal/vabavaratalgud/wiki/Graafikakaardi-tarkvara)
* [SIS graafikakaart](https://github.com/alvatal/vabavaratalgud/wiki/SIS-graafikakaart)
* [Uusim LibreOffice](https://github.com/alvatal/vabavaratalgud/wiki/Uusim-LibreOffice)
* [Bash'i aliased](https://github.com/alvatal/vabavaratalgud/wiki/Bash-alias)
* [Bash'i seaded](https://github.com/alvatal/vabavaratalgud/wiki/Bashi-seaded)
* [Kell LXDE-s](https://github.com/alvatal/vabavaratalgud/wiki/LXDE-kella-seaded)
* [Varamud Ubuntule](https://github.com/alvatal/vabavaratalgud/wiki/Varamud-Ubuntule)
* [Regioonidega DVD](https://github.com/alvatal/vabavaratalgud/wiki/Regioonidega-DVD)
* [Ubuntu esmased programmid](https://github.com/alvatal/vabavaratalgud/wiki/Ubuntu-esmased-programmid)
* [Google Hangout](https://github.com/alvatal/vabavaratalgud/wiki/Google-Hangout)
* [Ubuntu mittevabad lisad](https://github.com/alvatal/vabavaratalgud/wiki/Ubuntu-mittevabad-lisad)
* [Vanemakontroll](https://github.com/alvatal/vabavaratalgud/wiki/Vanemakontroll)
* [Arvutiga töötamise tervishoid - Workrave](https://github.com/alvatal/vabavaratalgud/wiki/Workrave)
* [Pilvekettad](https://github.com/alvatal/vabavaratalgud/wiki/Pilvekettad)
* [Saaleala efektiivsus](https://github.com/alvatal/vabavaratalgud/wiki/Saaleala-efektiivsus)
* [Saaleala lisamine](https://github.com/alvatal/vabavaratalgud/wiki/Saaleala-lisamine) 
* [LXDE ikoonid](https://github.com/alvatal/vabavaratalgud/wiki/LXDE-ikoonid)  
* [EMHI ekraanividin](https://github.com/alvatal/vabavaratalgud/wiki/EMHI-ekraanividin)
* [Adobe Reader (Debiani-põhised distrod)](https://github.com/alvatal/vabavaratalgud/wiki/Adobe-Reader-%28Debiani-p%C3%B5hised-distrod%29)

### numlock sisse
Seda siis mõistlik vaid lauaarvutile sättida.  
`sudo apt-get update && sudo apt-get -y install numlockx && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  

_sudo nano /etc/rc.local_  
`/usr/bin/numlockx on`  
`exit 0`  
nano kiirklahvid: F3 salvestab, F2 väljub.

### Toitenupp
Kui mingil põhjusel vaja arvuti sulgeda toitenupule vajutades.  
Vajadusel luua eelnevalt kataloog: `sudo mkdir /etc/acpi/`  

Loome/avame faili: `sudo nano /etc/acpi/powerbtn.sh`

faili sisuks kirjutada:
`/sbin/shutdown -P now "Power button pressed"`