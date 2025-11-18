## 1️⃣ FTP zerbitzaria instalatu

```bash
sudo apt update
sudo apt install vsftpd -y
```

> OpenSSH bezala, VSFTPD instalatzen dugu FTP/FTPS zerbitzaria izateko.

---

## 2️⃣ FTP erabiltzailea sortu

### `frontuser` erabiltzaile pertsonalizatua

```bash
sudo adduser --home /srv/ftp/frontuser --shell /bin/bash frontuser
sudo passwd frontuser
```

> `--home /srv/ftp/frontuser` → karpeta pertsonalizatua erabiltzailearentzat.  
> `--shell /bin/bash` → shell bat ematen dio (FTP erabilera baimenduta).

---

## 3️⃣ FTP karpeten baimenak ezarri

```bash
sudo mkdir -p /srv/ftp/frontuser
sudo chown frontuser:frontuser /srv/ftp/frontuser
sudo chmod 755 /srv/ftp/frontuser
```

> Frontuser erabiltzailearen home karpeta sortzen dugu eta baimen egokiak jartzen ditugu (irakurri/ idatzi 755).

---

### Karpeta anonimoa

```bash
sudo mkdir -p /srv/ftp/public
sudo chown ftp:ftp /srv/ftp/public
sudo chmod 755 /srv/ftp/public
```

> Anonimoentzako karpeta `/srv/ftp/public` sortzen dugu, baimen kontrolatua (irakurri/ idatzi).

---

## 4️⃣ vsftpd konfigurazioa (`/etc/vsftpd.conf`)

```text
# Escucha solo IPv4
listen=YES
listen_ipv6=NO

# Logs
xferlog_enable=YES
xferlog_file=/var/log/vsftpd.log

# Usuarios locales
local_enable=YES

# Restricciones y chroot
chroot_local_user=YES
write_enable=YES
allow_writeable_chroot=YES
secure_chroot_dir=/var/run/vsftpd/empty

# ANONIMO
anonymous_enable=YES
anon_root=/srv/ftp/public
anon_upload_enable=YES
anon_mkdir_write_enable=YES
anon_other_write_enable=YES
ascii_upload_enable=NO
ascii_download_enable=NO
idle_session_timeout=300
data_connection_timeout=120

# TLS / FTPS
ssl_enable=YES
allow_anon_ssl=YES
force_local_data_ssl=NO
force_local_logins_ssl=NO
rsa_cert_file=/etc/ssl/private/vsftpd.pem
rsa_private_key_file=/etc/ssl/private/vsftpd.pem

# Pasivo
pasv_enable=YES
pasv_min_port=30000
pasv_max_port=30100
```

> Lerro bakoitza azalduz:  
> - `listen=YES` → Zerbitzaria IPv4 bakarrik entzuten du.  
> - `listen_ipv6=NO` → IPv6 ez da erabiliko.  
> - `xferlog_enable=YES` → Transferentzia logak aktibatuta.  
> - `xferlog_file=/var/log/vsftpd.log` → Transferentzia logen fitxategiaren kokapena.  
> - `local_enable=YES` → Tokiko erabiltzaileek saioa hasi dezakete.  
> - `chroot_local_user=YES` → Erabiltzaile lokal bakoitza bere home karpetara mugatzen da.  
> - `write_enable=YES` → Idazteko aukera baimenduta daude tokiko erabiltzaileentzat.  
> - `allow_writeable_chroot=YES` → Chroot egoeran dauden erabiltzaileek karpeta idaz dezakete.  
> - `secure_chroot_dir=/var/run/vsftpd/empty` → Chroot seguruentzako karpeta hutsa.  
> - `anonymous_enable=YES` → Anonimoek FTP zerbitzarira sar daitezke.  
> - `anon_root=/srv/ftp/public` → Anonimoentzako erroa `/srv/ftp/public`.  
> - `anon_upload_enable=YES` → Anonimoek fitxategiak igo ditzakete.  
> - `anon_mkdir_write_enable=YES` → Anonimoek karpetak sor ditzakete.  
> - `anon_other_write_enable=YES` → Beste idazketa aukera batzuk anonimoentzako baimenduta.  
> - `ascii_upload_enable=NO` → ASCII moduan fitxategiak igotzea ez da aktibatuta.  
> - `ascii_download_enable=NO` → ASCII moduan fitxategiak jaistea ez da aktibatuta.  
> - `idle_session_timeout=300` → 300 segundoko inaktibitatean sesioa automatikoki itxi.  
> - `data_connection_timeout=120` → 120 segundoko datu konexio epea.  
> - `ssl_enable=YES` → FTPS aktibatuta, konexio seguruak egiteko.  
> - `allow_anon_ssl=YES` → Anonimoek SSL erabil dezakete.  
> - `force_local_data_ssl=NO` → Tokiko datu trukea SSL gabe baimenduta.  
> - `force_local_logins_ssl=NO` → Tokiko loginak SSL gabe baimenduta.  
> - `rsa_cert_file=/etc/ssl/private/vsftpd.pem` → Zerbitzariaren SSL zertifikatu publikoa.  
> - `rsa_private_key_file=/etc/ssl/private/vsftpd.pem` → Zerbitzariaren giltza pribatua.  
> - `pasv_enable=YES` → FTP pasibo modua aktibatuta.  
> - `pasv_min_port=30000` → Pasibo moduan erabiliko diren portu minimoa.  
> - `pasv_max_port=30100` → Pasibo moduan erabiliko diren portu maximoa.

---

## 5️⃣ Erabiltzaileak denegatu FTP-rako

```text
/etc/ftpusers
```

> Honako erabiltzaileak egin behar dira:  
> root, daemon, bin, sys, sync, games, man, lp, mail, news, uucp, nobody, t3, backuser  

> Hau segurtasunaren alde: erabiltzaile kritikoak, baita SSH bakarrik erabiliko dutenak, FTP-rako debekatuta daude.

---

## 6️⃣ FTPS Zertifikatua sortu

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/ssl/private/vsftpd.pem \
-out /etc/ssl/private/vsftpd.pem
```

> Zertifikatua sortzen dugu autoziurtatua, 1 urteko iraupenarekin, FTPS konexio seguruak egiteko.

> Eskatzen diren datuak adibidez:  
> - Common Name (CN): zerbitzari3.edu  
> - Organization (O): FpsanturtzuLh  
> - Organizational Unit (OU): IT  
> - Country (C): ES  
> - State or Province (ST): Bizkaia  
> - Locality (L): Bilbao

> Zertifikatua erabiltzen da:  
> - `rsa_cert_file=/etc/ssl/private/vsftpd.pem`  
> - `rsa_private_key_file=/etc/ssl/private/vsftpd.pem`

---

## 7️⃣ Zerbitzaria berrabiarazi eta egiaztatu

```bash
sudo systemctl restart vsftpd
sudo systemctl enable vsftpd
sudo systemctl status vsftpd
```

> Zerbitzaria martxan jarri eta automatikoa egiteko, eta egoera egiaztatzeko.

---

## ✅ Laburpena

```text
- Tokiko erabiltzaileak bere home karpetan bakarrik sartzen dira.
- Anonimoak `/srv/ftp/public` karpetan sartzen dira mugatuta.
- FTPS aktibatuta dago, autoziurtatutako zertifikatuekin.
- Erabiltzaile kritikoak eta SSH bakarrik erabiltzen dutenak FTP-rako debekatuta daude.
- Portu pasiboak 30000-30100 artean mugatuta daude.
```
