### Distro valik
* [Estobuntu](http://estobuntu.org/allalaadimine)

### Paigaldamine
Palume paigaldada Linux järgmiselt:
* swap = RAM (võiks olla ⩾4GB)
* / umbes 10 GB (kui ruumi on)
* /home ülejäänud kettaosa

Oluline on /home eraldi kettaosale paigaldada, et pärast lihtsam oleks.

### Alglaadimise parameetrid
* https://help.ubuntu.com/community/BootOptions
* https://wiki.ubuntu.com/Kernel/KernelBootParameters

### Monitor
* http://viki.pingviin.org/Monitori_resolutsiooni_ja_sageduse_muutmine

### LibreOffice
`sudo add-apt-repository -y ppa:libreoffice/ppa && sudo apt-get update && sudo apt-get -y dist-upgrade && sudo apt-get -y install libreoffice libreoffice-help-et libreoffice-l10n-et libreoffice-nlpsolver libreoffice-ogltrans libreoffice-presentation-minimizer libreoffice-report-builder libreoffice-style-galaxy libreoffice-templates && sudo apt-get -y remove libreoffice-style-tango && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

lõikepildid lisaks (maht ~730 MB):
`sudo apt-get update && sudo apt-get -y dist-upgrade && sudo apt-get -y install openclipart-libreoffice openclipart2-libreoffice && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`

### Uuendamine
`sudo apt-get update && sudo apt-get -y dist-upgrade && sudo ldconfig && sudo dpkg --configure -a && sudo apt-get clean`