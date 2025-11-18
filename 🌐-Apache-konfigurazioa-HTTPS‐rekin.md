## 1️⃣ Sistema eguneratu

```bash
sudo apt update
sudo apt upgrade -y
```

> Apache instalatu aurretik, zerbitzariaren paketeak eta biltegiak eguneratzen ditugu segurtasun eta egonkortasunarako.

---

## 2️⃣ Apache eta beharrezko moduluek instalatu

```bash
sudo apt install apache2 -y
sudo apt install php libapache2-mod-php php-mysql -y
sudo a2enmod rewrite ssl
sudo systemctl restart apache2
```

> `rewrite` → Redirekzio arauak eta `.htaccess` fitxategiak erabiltzeko aukera ematen du.  
> `ssl` → HTTPS konexio seguruak aktibatzen ditu.  

---

## 3️⃣ Zertifikatu autofirmatuak sortu

> Zertifikatu desberdinak sortzen dira frontend eta backendentzako `/etc/ssl/apache2/` karpetan.

### Frontend (www.talde3.edu)

```bash
sudo openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout /etc/ssl/apache2/talde3_frontend.key \
  -out /etc/ssl/apache2/talde3_frontend.crt
```

> Zertifikatuaren datuak:  
> - Common Name (CN): www.talde3.edu  
> - Organization (O): FpSanturtziLh  
> - Organizational Unit (OU): IT  

### Backend (www.zerbitzari3.edu)

```bash
sudo openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout /etc/ssl/apache2/talde3_backend.key \
  -out /etc/ssl/apache2/talde3_backend.crt
```

> Zertifikatuaren datuak:  
> - Common Name (CN): www.zerbitzari3.edu  
> - Organization (O): FpSanturtziLh  
> - Organizational Unit (OU): IT  

---

## 4️⃣ Zertifikatuen baimenak ezarri

```bash
sudo chown root:root /etc/ssl/apache2/talde3_*.*
sudo chmod 600 /etc/ssl/apache2/talde3_*.key
sudo chmod 644 /etc/ssl/apache2/talde3_*.crt
```

> `.key` fitxategiak soilik root-ek irakur ditzake, segurtasunagatik.  
> Apache-k `.crt` fitxategiak irakur ditzake, HTTPS zerbitzua aktibatuta egon dadin.

---

## 5️⃣ Virtual Hosts konfiguratu

### Frontend

**Fitxategia:** `/etc/apache2/sites-available/frontend.conf`

```apache
<VirtualHost *:80>
    ServerName www.talde3.edu
    RewriteEngine on
    RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</VirtualHost>

<VirtualHost *:443>
    ServerName www.talde3.edu

    DocumentRoot /srv/www/25-26-ERRONKA-TALDE3/frontend
    <Directory /srv/www/25-26-ERRONKA-TALDE3/frontend>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    SSLEngine on
    SSLCertificateFile /etc/ssl/apache2/talde3_frontend.crt
    SSLCertificateKeyFile /etc/ssl/apache2/talde3_frontend.key

    ErrorLog ${APACHE_LOG_DIR}/talde3-error.log
    CustomLog ${APACHE_LOG_DIR}/talde3-access.log combined
</VirtualHost>
```

> HTTP konexio guztiak automatikoki HTTPS-ra bideratzen dira.  
> `/frontend` karpetara sarbidea guztiz baimenduta dago.

---

### Backend

**Fitxategia:** `/etc/apache2/sites-available/backend.conf`

```apache
<VirtualHost *:80>
    ServerName www.zerbitzari3.edu
    RewriteEngine on
    RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</VirtualHost>

<VirtualHost *:443>
    ServerName www.zerbitzari3.edu

    DocumentRoot /srv/www/25-26-ERRONKA-TALDE3/backend
    <Directory /srv/www/25-26-ERRONKA-TALDE3/backend>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require ip 192.168.202.162
    </Directory>

    SSLEngine on
    SSLCertificateFile /etc/ssl/apache2/talde3_backend.crt
    SSLCertificateKeyFile /etc/ssl/apache2/talde3_backend.key

    ErrorLog ${APACHE_LOG_DIR}/zerbitzari3-error.log
    CustomLog ${APACHE_LOG_DIR}/zerbitzari3-access.log combined
</VirtualHost>
```

> Bakarrik frontend IP-tik (192.168.202.162) sartzea baimenduta.  
> HTTP konexio guztiak HTTPS-ra automatikoki bideratzen dira.

---

## 6️⃣ Virtual Hosts aktibatu

```bash
sudo a2ensite frontend.conf
sudo a2ensite backend.conf
sudo systemctl reload apache2
```

> Konfigurazioak aktibatu eta Apache berrikargatu aldaketak aplikatzeko.

---

## 7️⃣ Egiaztapenak

- Nabigatzailean sartu: `https://www.talde3.edu` eta `https://www.zerbitzari3.edu`.  
> Ohartarazpen segurantzako agertuko da, zertifikatu autofirmatua delako.

- Logak ikusi eta kontrolatu:

```bash
tail -f /var/log/apache2/talde3-error.log
tail -f /var/log/apache2/talde3-access.log
tail -f /var/log/apache2/zerbitzari3-error.log
tail -f /var/log/apache2/zerbitzari3-access.log
```

---

## 8️⃣ Ohar osagarriak

- Virtual Host bakoitzak bere logak eta zertifikatuak ditu.  
- HTTP → HTTPS redirekzioa konexio guztiak seguruak izateko.  
- Konfigurazio honek frontend eta backend banatuta prestatzen du, sarbide kontrolarekin.