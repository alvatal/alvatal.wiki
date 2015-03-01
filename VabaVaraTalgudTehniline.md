### Distro valik
* [Estobuntu](http://estobuntu.org/allalaadimine) - ID-kaarditarkvara kohe kaasas
* [Mageia](https://www.mageia.org/et/downloads/) - ID-kaarditarkvara kohe kaasas
* [Ubuntu](http://www.ubuntu.com/download/desktop) ja [selle ametlikud versioonid](https://wiki.ubuntu.com/UbuntuFlavors) | [Ubuntu derivaadid](https://wiki.ubuntu.com/DerivativeTeam/Derivatives)
* [Linux Mint](http://www.linuxmint.com/download.php)
* [Elementary OS](http://elementary.io/): [viimane stabiilne](http://sourceforge.net/projects/elementaryos/files/stable/) | [beta](http://sourceforge.net/projects/elementaryos/files/unstable/)
* [openSUSE](http://software.opensuse.org/)
* [Arch Linux](https://www.archlinux.org/download/)
* [Vaba Tarkvara Fondi poolt soovitatud Linuxi distrod](http://www.gnu.org/distros/free-distros.html)
* Teisi valikuid: [distrowatch.com](http://distrowatch.com/) | [linux.com](http://www.linux.com/directory/Distributions/desktop)  
Soovitav on valida Estobuntu või Mageia kus ID-kaarditarkvara kohe kaasas on. Kui on soov midagi muud paigaldada siis oluline on, et selle eripäradega toime tullakse.
* [ülevaade 2015 aasta soovitustest distrote osas](http://www.linux.com/news/software/applications/810295-the-top-11-best-linux-distros-for-2015)

### Paigaldamine
Palume paigaldada Linux järgmiselt:
* swap = RAM (võiks olla ⩾4GB)
* / umbes 10 GB (kui ruumi on ja soov lisatarkvara paigaldada siis ka rohkem)
* /home ülejäänud kettaosa  
Oluline on /home eraldi kettaosale paigaldada, et pärast lihtsam oleks.  
Kui ei taha paigaldus käivituda siis vaata alglaadimise parameetreid:  
 * https://help.ubuntu.com/community/BootOptions
 * https://wiki.ubuntu.com/Kernel/KernelBootParameters

### Kettajaotiste tabel
Mõnikord tekib probleem, et süsteem ei käivitu peale paigaldamist. Probleem võib olla [GPT](http://en.wikipedia.org/wiki/GUID_Partition_Table) tabelis. Selle tulemusena võib olla vajalik kettajaotiste uuesti tegemine teises arvutis. Näiteks programmi gParted abil luua MSDOS tüüpi kettajaotustabel ning ka vajaminevad kettajaotised ja need formaatida. Edasi paigaldada süsteem loodud kettajaotistele.  

Olemasolevale Ubuntu Linuxile gParted'i paigaldamine:  
`sudo apt-get update && sudo apt-get -y install gparted && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

### Süsteemi esimene uuendamine peale paigaldamist
Esmalt luba partnerite varamu:  
`sudo nano /etc/apt/sources.list`  
kui veel ei ole siis eemalda trellid järgmiste ridade eest:  
`deb http://archive.canonical.com/ubuntu trusty partner`  
`deb http://extras.ubuntu.com/ubuntu trusty main`  
Salvesta, sulge ja käivita uuendamine:  
`sudo apt-get update && sudo apt-get -y dist-upgrade && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean && sudo update-grub && sudo reboot`  
Arvutile tehakse taaskäivitus kuna muuhulgas uuendati ära ka [tuum](http://et.wikipedia.org/wiki/Linux_%28tuum%29).

### Vanade tuumade eemaldamine
**NB! Seda teha siis kui juba töötatakse uusima tuuma pealt!** | [Allikas](https://ubuntugenius.wordpress.com/2011/01/08/ubuntu-cleanup-how-to-remove-all-unused-linux-kernel-headers-images-and-modules/)  
Vaatame olemasolevaid tuumi: `ls -l /boot`  
Vaatame, millise tuuma pealt töötame: `uname -r`  
Kui ei tööta uusima tuuma pealt siis käivita: `sudo update-grub && sudo reboot`  
Eemaldame vanad tuumad:  
`dpkg -l 'linux-*' | sed '/^ii/!d;/'"$(uname -r | sed "s/\(.*\)-\([^0-9]\+\)/\1/")"'/d;s/^[^ ]* [^ ]* \([^ ]*\).*/\1/;/[0-9]/!d' | xargs sudo apt-get -y purge`

### ID-kaarditarkvara Ubuntule ja selle sugulastele
Toetatud on nii 32-bit kui 64-bit - https://installer.id.ee/?lang=est&os=linux  
`wget https://installer.id.ee/media/install-scripts/install-esteid-ubuntu.sh && sudo sh install-esteid-ubuntu.sh && rm install-esteid-ubuntu.sh`  

Vajadusel muuta ära distro nimi. Laadi skript alla: [kas otse](https://installer.id.ee/media/install-scripts/install-esteid-ubuntu.sh) või terminalis - `wget https://installer.id.ee/media/install-scripts/install-esteid-ubuntu.sh` ja ava lemmik tekstiredaktoriga.

Skripti alguses siis vaja muuta (rida 5):  
_on kirjutatud_ `OPSYS=$(cat /etc/lsb-release | grep CODENAME= | sed -e 's/DISTRIB_CODENAME=//')`  
_kirjutada_ `OPSYS=trusty`  

Siin "trusty" vastab Ubuntu 14.04 LTS ja selle baasil tehtud distro nimele. ID-kaardi baastarkvara 3.91 on toetatud veel ka Ubuntu 13.10 (saucy) kuid see Ubuntu versioon ei ole enam ametlikult toetatud ja on soovitav vahetada välja Ubuntu 14.04 LTS vastu. Võib testida ka teiste Debiani-põhiste distrotega - võib minna õnneks. Uurida välja, mille baasil see teine distro on tehtud (Ubuntu 14.04 või Ubuntu 13.10) ja vastavat nime siis kasutada. Siit omakorda võib uurida, et millise Debiani baasil  [Vt ka kuidas koodnime leida](http://askubuntu.com/questions/450298/how-to-get-ubuntu-distributions-full-code-name)
* [Ubuntu põlvnemine on kirjas failis /etc/debian_version](http://askubuntu.com/questions/445487/which-ubuntu-version-is-equivalent-to-debian-squeeze) | [Debiani versioonid](https://www.debian.org/releases/)
* Linux Mint'i põlvnemine: [Wikipedia](http://en.wikipedia.org/wiki/List_of_Linux_Mint_releases#Release_history) | [Linux Mint'i koduleht](http://www.linuxmint.com/oldreleases.php)
* [Elementary OS](http://en.wikipedia.org/wiki/Elementary_OS#Versions) põlvneb vaid Ubuntu LTS-versioonidel

### Netipulk
[Elisa juhis netipulga seadistamiseks](https://www.elisa.ee/et/Eraklient/tugiinfo/artikkel/Internet/Mobiilne-internet-%28Mint%29/26).  
Kohe töötab näiteks [ZTE MF823](http://pingviin.org/ftopic9660.html).  
Otsi Pingviini Vikist sõna ["huawei"](http://viki.pingviin.org/index.php?title=Eri%3ASearch&search=huawei&go=Mine), ["zte"](http://viki.pingviin.org/index.php?search=zte&ns0=1&title=Eri%3ASearch&fulltext=Search&fulltext=Otsi) või mis iganes modemi tootja nimi on. Abi leiab ka [usb-modeswitch veebist](http://www.draisberghof.de/usb_modeswitch/).  
**Huawei E3276 ühenduse loomine:**  
`wget http://pingviin.org/talgud/huawei-4g-e3276.pl && sudo perl huawei-4g-e3276.pl`

### Ikoonid töölauale
See on mõeldud Ubuntule. Lubuntu, Estobuntu jaoks on eraldi teema allpool. Paigalda [Ubuntu Tweak](http://ubuntu-tweak.com/):  
`sudo add-apt-repository -y ppa:tualatrix/ppa && sudo apt-get update && sudo apt-get -y install ubuntu-tweak && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  
Ava Ubuntu Tweak ja liigu: `Tweaks->Desktop icons` ja vali, milliseid ikoone töölauale soovid.  

### Fixubuntu
https://fixubuntu.com/  
`wget -q https://fixubuntu.com/fixubuntu.sh && sh fixubuntu.sh && rm fixubuntu.sh`  

### Monitor
* http://viki.pingviin.org/Monitori_resolutsiooni_ja_sageduse_muutmine

### Graafikakaardi tarkvara
Vaatame, mis graafikakaart on ja millise juhtprogrammiga töötab:  
`lspci -k | grep -A 2 -i "VGA"`  

Kui on Inteli graafikakaart siis [tarkvara leiab siit](https://01.org/linuxgraphics/downloads).  
ATI-AMD, nVidia puhul on Ubuntus [rakendus "Additional drivers"](http://askubuntu.com/questions/47506/how-do-i-install-additional-drivers).

3D-kiirenduse testimiseks paigaldame:  
`sudo apt-get update && sudo apt-get -y install mesa-utils mesa-utils-extra && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  

Testimiseks saab terminali kirjutada nii enne kui pärast graafikakaardi tarkvara paigaldamist:
* glxgears - üks põhilisemaid teste
* glxdemo
* glxheads
* glxinfo  
Kes soovivad põhjalikumalt testida siis sobib [Phoronix Test Suite](http://www.phoronix-test-suite.com/)

Lisainfo:
* [nVidia UNIX'i juhtprogrammide leht](http://www.nvidia.com/object/unix.html) | [Ubuntu juhis](https://help.ubuntu.com/community/BinaryDriverHowto/Nvidia)
* [ATI-AMD juhend Ubuntu wiki's](https://help.ubuntu.com/community/BinaryDriverHowto/AMD) | [32-bit Ubuntu](http://support.amd.com/en-us/download/desktop?os=Ubuntu+x86+32) | [64-bit Ubuntu](http://support.amd.com/en-us/download/desktop?os=Ubuntu+x86+64) | [32-bit & 64-bit Linux](http://support.amd.com/en-us/download/desktop?os=Linux+x86) | [ATI-AMD allalaadimisleht](http://support.amd.com/en-us/download)
* [Teiste graafikakaartide juhised Ubuntu wiki's](https://help.ubuntu.com/community/BinaryDriverHowto)

### SIS graafikakaart
`wget http://pingviin.org/talgud/sis-graafika.txt -O sis-graafika.sh && sudo bash sis-graafika.sh`  
või:  
`sed -i "s/splash/splash xforcevesa/g" /etc/default/grub && sudo update-grub && sudo mkdir /etc/X11/xorg.conf.d && sudo echo 'Section "Device"' > /etc/X11/xorg.conf.d/20-vesa.conf && sudo echo 'Identifier "My GPU"' >> /etc/X11/xorg.conf.d/20-vesa.conf && sudo echo 'Driver "vesa"' >> /etc/X11/xorg.conf.d/20-vesa.conf && sudo echo 'EndSection' >> /etc/X11/xorg.conf.d/20-vesa.conf`


### LibreOffice
`sudo add-apt-repository -y ppa:libreoffice/ppa && sudo apt-get update && sudo apt-get -y dist-upgrade && sudo apt-get -y install libreoffice libreoffice-help-et libreoffice-l10n-et libreoffice-nlpsolver libreoffice-ogltrans libreoffice-presentation-minimizer libreoffice-report-builder libreoffice-style-galaxy libreoffice-templates && sudo apt-get -y remove libreoffice-style-tango && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

lõikepildid lisaks (maht ~730 MB):
`sudo apt-get update && sudo apt-get -y dist-upgrade && sudo apt-get -y install openclipart-libreoffice openclipart2-libreoffice && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

### Bash'i aliased
Ava tekstiredaktor:
* `leafpad ~/.bash_aliases` - graafiline (LXDE, XFCE)
* `gedit ~/.bash_aliases` - graafiline (Gnome)
* `kate ~/.bash_aliases` - graafiline (KDE)
* `pluma ~/.bash_aliases` - graafiline (Mate)
* `nano ~/.bash_aliases` - terminalis (F3 salvestab, F2 väljub)

Vt [artikkel aliased](http://viki.pingviin.org/Alias)


`alias u='sudo apt-get update && sudo apt-get dist-upgrade'`  
`alias k='sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean'`  
`alias i='sudo apt-get install'`  
`alias o='sudo apt-cache search'`  
`alias n='sudo apt-cache show'`  
`alias e='sudo apt-get remove'`  
`alias ae='sudo apt-get autoremove'`  
`alias p='sudo apt-cache policy'`  
`alias f='sudo apt-get install -f'`  

### Bash'i seaded
**nano ~/.basrc**

`HISTFILESIZE=0`

`force_color_prompt=yes`

### Kell LXDE-s
seaded  ~/.config/lxpanel/Lubuntu/panels/panel

* kella vorming:  %A, %e.%B %Y %X
* kohtspikri vorming: %A, %e.%B %Y

[Allikas](https://help.ubuntu.com/community/Lubuntu/Documentation/CustomizingTheClock)

### Varamud
* sudo add-apt-repository -y ppa:rvm/smplayer
* sudo add-apt-repository -y ppa:otto-kesselgulasch/gimp
* sudo add-apt-repository -y ppa:inkscape.dev/stable
* sudo add-apt-repository -y ppa:mc3man/trusty-media - [spetsiaalselt Ubuntu 14.04 LTS ja selle sugulaste jaoks](https://launchpad.net/~mc3man/+archive/ubuntu/trusty-media)
* sudo apt-add-repository -y ppa:ubuntu-x-swat/x-updates
* sudo apt-add-repository -y ppa:gnome3-team/gnome3

### libdvdcss
Krüpteeritud (regioonidega) DVD-de mängimiseks.  
`wget -qO - http://download.videolan.org/pub/debian/videolan-apt.asc | sudo apt-key add - && sudo sh -c 'echo "deb http://download.videolan.org/pub/debian/stable/ /" > /etc/apt/sources.list.d/libdvdcss.list && sudo apt-get update && sudo apt-get -y install libdvdcss2 && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

### Esmased programmid
Paigaldame igapäevaseks tegevuseks vajalikud programmid ja teeme taaskäivituse:  
`sudo apt-get update && sudo apt-get -y install libdvdcss2 vlc smplayer smtube smplayer-themes smplayer-skins smplayer-translations cups-pdf inkscape gimp gimp-data-extras chromium-browser chromium-browser-l10n chromium-codecs-ffmpeg-extra pepperflashplugin-nonfree skype && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean && sudo reboot`

### Google Hangout plugin
Vaata, mis süsteem on: `uname -a` - kui näed muuhulgas x86_64 siis on 64-bit, vastasel juhul 32-bit.  
Laadi alla: https://www.google.com/tools/dlpage/hangoutplugin/download.html  
Paigalda:
* 32-bit: `sudo dpkg -i google-talkplugin_current_i386.deb && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`
* 64-bit: `sudo dpkg -i google-talkplugin_current_amd64.deb && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  

Automaatkäivituse lubamine Google Hangout'i jaoks:  
* ava _Seaded_ ning _Süsteem_ all märgi linnuke valiku _Jätka taustarakenduste käitamist pärast Chromiumi sulgemist_ ees
* kui on töölauakeskkonnal vastav lahendus olemas (vt [Ubuntu puhul](http://askubuntu.com/questions/48321/how-do-i-start-applications-automatically-on-login)) siis lisa selle kaudu `chromium-browser --no-startup-window`
* kõikide teiste puhul ava lemmik tekstiredaktor ja kirjuta sinna sisse:  
`[Desktop Entry]`  
`Version=1.0`  
`Name=Chromium autostart`  
`GenericName=Web Browser`  
`Comment=Access the Internet`  
`Exec=chromium-browser --no-startup-window`  
`Terminal=false`  
`X-MultipleArgs=false`  
`Type=Application`  
`Icon=chromium-browser`  
`Categories=Network;WebBrowser;`  
`MimeType=text/html;text/xml;application/xhtml_xml;x-scheme-handler/http;x-scheme-handler/https;`  
`StartupWMClass=Chromium-browser`  
`StartupNotify=true`  

Salvesta see `~/.config/autostart/chromium-autostart.desktop` nimega. Seejärel ava Chromiumi seaded ja logi soovitud kasutajaga sisse.

### Ubuntu mittevabad lisad
Otsida kas siis Tarkvarakeskuse või ka Synaptic'u vahendusel sõna _restricted_ ja paigaldada üks neist pakettidest. [Lisalugemist leiab siit](https://help.ubuntu.com/community/RestrictedFormats).  
* **Kubuntu:** `sudo apt-get update && sudo apt-get -y install kubuntu-restricted-extras kubuntu-restricted-addons && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`
* **Lubuntu:** `sudo apt-get update && sudo apt-get -y install lubuntu-restricted-extras lubuntu-restricted-addons && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`
* **Ubuntu:** `sudo apt-get update && sudo apt-get -y install ubuntu-restricted-extras ubuntu-restricted-addons && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`
* **Xubuntu:** `sudo apt-get update && sudo apt-get -y install xubuntu-restricted-extras xubuntu-restricted-addons && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

Vajadusel paigalda Synaptic:  
`sudo apt-get update && sudo apt-get -y install synaptic && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean` ja seadista:  
* Üldist->Näita pakettide omadusi põhiaknas
* Seaded->Eelistused->Failid->Kustuta allalaaditud paketid peale paigaldamist
* Seaded->Eelistused->Failid->Ajalugu->Kustuta ajaloo failid, mis on vanemad kui 30 päeva


### Vanemakontroll
Esmalt vaja luua 2 kasutajat, millest üks peab olema tavakasutaja õigustes - seda kasutajat saabki siis piirama hakata. Saab piirata arvuti kasutusaega: ajavahemik sisselogimiseks (nt kl 7-21) ja kestvus kasutamiseks (nt 2 tundi) valitud ajavahemikus. Saab ka eraldi nädalapäevade kaupa määrata.

[Varamu info](https://launchpad.net/~mjasnik/+archive/ubuntu/ppa) | [Õpetus](http://www.omgubuntu.co.uk/2014/05/timekpr-restrict-computer-access-ubuntu)

`sudo add-apt-repository -y ppa:mjasnik/ppa && sudo apt-get update && sudo apt-get install -y timekpr && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

###Workrave
Programm tööhoolikutele - silmade tervise hoidmiseks. Tervislik on 45 min töötamise järel teha 15 min pausi - tõusta arvuti tagant püsti, võimelda, ringi liikuda, teha lõdvestavaid harjutusi silmadele.

[Varamu info](https://launchpad.net/~rob-caelers/+archive/workrave)

`sudo add-apt-repository -y ppa:rob-caelers/workrave && sudo apt-get update && sudo apt-get install -y workrave && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

### Pilvekettad
* Dropbox `sudo apt-key adv --keyserver pgp.mit.edu --recv-keys 5044912E && sudo add-apt-repository "deb http://linux.dropbox.com/ubuntu $(lsb_release -sc) main" && sudo apt-get update && sudo apt-get install dropbox` | [Sõbralink konto tegemiseks](https://db.tt/hsjZQlJl)

* Mega Sync pakub 50 GB tasuta ja seda tugeva krüptoga (vaid kasutajal on ligipääs). Asub Uus-Meremaal. [Allikas](http://www.webupd8.org/2014/09/download-megasync-for-linux-desktops.html) | [Laadi alla](https://mega.co.nz/#sync!linux) | Paigaldamine: `sudo dpkg -i paketinimi.deb` - asenda "paketinimi" reaalselt allalaaditud nimega. Vajadusel paranda sõltuvused aliase f abil (`sudo apt-get install -f`).

* [Teisi pilvekettaid](http://free-online-backup-services.com/)

### Saaleala efektiivsem kasutamine
[Allikas](https://help.ubuntu.com/community/SwapFaq). Optimeerime saaleala kasutust efektiivsemaks.
* `sudo nano /etc/sysctl.conf`
* lõppu lisa: `vm.swappiness=10`
* salvestamiseks F3 ja väljumiseks F2  
Peale taaskäivitamist jõustub seadistus.

### Saaleala lisamine
`wget http://pingviin.org/talgud/lisa_swap.txt -O lisa_swap.sh && sudo bash lisa_swap.sh`  
või:  
Tekitada skript (ava tekstiredaktor: leafpad, gedit, kate vms):  
`#!/bin/bash`  
`read -p "Sisesta swapi suurus (MB) [2048]: " size`  
`if [ -z "$size" ]; then`  
	`size=2048`  
`fi`  

`if echo $size | grep "^[0-9]*$" > /dev/null; then`  
	`dd if=/dev/zero of=/swp_file bs=1M count=$size`  
	`mkswap /swp_file`  
	`chown root: /swp_file`  
	`chmod 0600 /swp_file`  
	`swapon -p10 /swp_file`  
	`sed -i 's/ sw / sw,pri=100 /g' /etc/fstab`  
	`echo -e "/swp_file\tswap\tswap\tdefaults,pri=10\t0\t0" >> /etc/fstab`  
	`free -m`  
`else`  
	`echo "Sisesta ainult number"`  
	`exit 1`  
`fi`  
Salvesta see saaleala.sh nimega ning käivita terminalis: `sudo sh saaleala.sh`  

### Ikoone LXDE töölauale
Mõned neist sobivad ka teistele töölauakeskkondadele. Siintoodud *.desktop failid on soovitav lisaks töölauale salvestada ka `~/.local/share/applications/` kataloogi. Kui soovitakse neid ka külalise kasutajale ja veel loomata kasutajatele siis `/etc/skel/Töölaud/` ja `/etc/skel/.local/share/applications/` kataloogi tuleks loodud ikoonid veel kopeerida.

Teha kindlaks optilise seadme tähis: `cat /proc/sys/dev/cdrom/info`  
Siin näites on see _/dev/sr0_  

_ava_optiline_seade.desktop_  
`[Desktop Entry]`  
`Name=Ava optiline seade`  
`Comment=Ava optiline seade`  
`Exec=eject /dev/sr0`  
`Terminal=false`  
`Type=Application`  
`Categories=AudioVideo;`  
`Icon=drive-optical`  

_sulge_optiline_seade.desktop_  
`[Desktop Entry]`  
`Name=Sulge optiline seade`  
`Comment=Sulge optiline seade`  
`Exec=eject -t /dev/sr0`  
`Terminal=false`  
`Type=Application`  
`Categories=AudioVideo;`  
`Icon=drive-optical`  

_arvuti.desktop_  
`[Desktop Entry]`  
`Type=Application`  
`Icon=computer`  
`Name=Arvuti`  
`GenericName=Arvuti`  
`Comment=Arvuti`  
`Categories=FileManager;Utility;Core;GTK;`  
`Exec=pcmanfm computer:///`  
`StartupNotify=true`  
`Terminal=false`  
`MimeType=x-directory/normal;inode/directory;`  

_kodu.desktop_  
`[Desktop Entry]`  
`Type=Application`  
`Icon=user-home`  
`Name=Kodu`  
`GenericName=Kodu`  
`Comment=Kodukataloog`
`Categories=FileManager;Utility;Core;GTK;`  
`Exec=pcmanfm %U`  
`StartupNotify=true`  
`Terminal=false`  
`MimeType=x-directory/normal;inode/directory;`   

_praht.desktop_  
`#!/usr/bin/env xdg-open`  
`[Desktop Entry]`  
`Version=1.0`  
`Name=Prügikast`  
`Comment=Prügikast`  
`Exec=pcmanfm trash:///`  
`Terminal=false`  
`X-MultipleArgs=false`  
`Type=Application`  
`Icon=gnome-stock-trash.svg`  
`Categories=Application;Desktop;Filemanager`  
`MimeType=text/html;text/xml;application/xhtml+xml;application/xml;application/vnd.mozilla.xul+xml;application/rss+xml;application/rdf+xml;image/gif;image/jpeg;image/png;`  
`StartupWMClass=Pcmanfm`  
`StartupNotify=true`  

_mangi_audio.desktop_  
`[Desktop Entry]`  
`Name=Mängi heliplaati`  
`Comment=Mängi heliplaati`  
`Exec=vlc cdda:///dev/sr0`  
`Terminal=false`  
`Type=Application`  
`Categories=AudioVideo;`  
`Icon=vlc`  

_mangi_DVD.desktop_  
`[Desktop Entry]`  
`Name=Mängi DVD-filmi`  
`Comment=Mängi DVD-filmi`  
`Exec=vlc dvd:///dev/sr0`  
`Terminal=false`  
`Type=Application`  
`Categories=AudioVideo;`  
`Icon=vlc`  

_mangi_VCD.desktop_  
`[Desktop Entry]`  
`Name=Mängi VideoCD filmi`  
`Comment=Mängi VideoCD filmi`  
`Exec=vlc vcd:///dev/sr0`  
`Terminal=false`  
`Type=Application`  
`Categories=AudioVideo;`  
`Icon=vlc`  

_randomwallpaper.desktop_  
`[Desktop Entry]`  
`Version=1.0`  
`Name=Juhuvalikuga taustapilt`  
`Comment=Vaheta juhuvalikuga taustapilti kaustast ~/Pildid/taustapildid - neid võib sinna ise lisada ja sealt eemaldada!`  
`Exec=bash -c 'pcmanfm -w "$(find ~/Pildid/taustapildid -type f | shuf -n1)"'`  
`Terminal=false`  
`Type=Application`  
`Categories=Utility;`  
`Icon=wallpaper`  

_sulge-arvuti.desktop_  
`[Desktop Entry]`  
`Type=Application`  
`Icon=/usr/share/icons/Humanity/actions/48/stock_exit.svg`  
`Name=Sulge arvuti`  
`GenericName=Arvuti`  
`Comment=Sulge arvuti`  
`Categories=FileManager;Utility;Core;GTK;`  
`Exec=/usr/bin/dbus-send --system --print-reply --dest="org.freedesktop.ConsoleKit" /org/freedesktop/ConsoleKit/Manager org.freedesktop.ConsoleKit.Manager.Stop`  
`StartupNotify=true`  
`Terminal=false`  
`MimeType=x-directory/normal;inode/directory;`  

### EMHI ekraanividin
http://www.ubuntuupdates.org/ppa/screenlets_stable  
`sudo add-apt-repository -y ppa:screenlets/ppa && sudo apt-get update && sudo apt-get -y install emhi-screenlet && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

### Adobe Reader
Seda enam edasi ei arendata - seega on turvarisk. Samas esineb PDF-faile, mida kuidagi muud moodi avatud ei saa.  

Paigaldamiseks:  
`wget http://ardownload.adobe.com/pub/adobe/reader/unix/9.x/9.5.5/enu/AdbeRdr9.5.5-1_i386linux_enu.deb && sudo dpkg -i AdbeRdr9.5.5-1_i386linux_enu.deb`  

seejärel sõltuvuste parandamiseks ja süsteemi korrastamiseks:  
`sudo apt-get install -f && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  

64-bit puhul paigalda **eelnevalt** lisaks:  
`sudo apt-get update && sudo apt-get -y install libgtk2.0-0:i386 libnss3-1d:i386 libnspr4-0d:i386 lib32nss-mdns libxml2:i386 libxslt1.1:i386 libstdc++6:i386 && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`  

vaikimisi failitüübi seose määramine: `mimeopen -d *.pdf`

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