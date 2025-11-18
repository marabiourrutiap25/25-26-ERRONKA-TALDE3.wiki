# 🏠 Zerbitzariaren Wiki - Hasiera

Ongi etorri Zerbitzariaren Wiki nagusira!  
Jarraian aurkituko dituzu gure zerbitzarian konfiguratutako tresna nagusiak eta haien erabilera.  
Hiru atal nagusi daude:

---

## 1️⃣ SSH konfigurazioa

SSH (Secure Shell) zerbitzariaren sarbidea segurtatzeko erabiltzen da.  
Wiki honetan azaldu dugu nola sortu erabiltzaileak, nola sortu eta kudeatu giltzak (`id_ed25519`), nola kopiatzen diren `Authorized_keys` fitxategiak eta nola aktibatzen den Pubkey Authentication.  
Horrez gain, erabiltzaile seguruak sortzeko prozesua eta baimen egokiak ezartzea azaltzen da.  

- Tokiko erabiltzaile bakoitza bere karpetan bakarrik sartzen da.
- `t3` eta `backuser` bezalako erabiltzaileak SSH bidez sarbidea izango dute.
- Pasahitz bidezko sarrera desaktibatuta dago, giltza publikoak erabiltzen dira segurtasun handiagoa lortzeko.

---

## 2️⃣ FTPS konfigurazioa

FTPS (FTP Secure) erabiltzaileek fitxategiak seguru igotzeko eta jaisteko aukera ematen du.  
Wiki honetan azaldu da nola sortu `frontuser` eta anonimoentzako karpetak, baimen egokiak ezarri, zerbitzaria konfiguratu (`/etc/vsftpd.conf`) eta FTPS zertifikatu autofirmatuak sortu.  

- Tokiko erabiltzaileek beren home karpetan bakarrik sartzen dira.
- Anonimoentzako sarbidea `/srv/ftp/public`-era mugatuta dago.
- Pasibo modua eta portu tarteak konfiguratuak daude (30000-30100).
- Segurtasun kontuengatik erabiltzaile kritikoak debekatuta daude FTP-rako.

---

## 3️⃣ Apache konfigurazioa HTTPS-rekin

Apache zerbitzariaren bidez gure web aplikazioa (frontend eta backend) seguru zerbitzatzen dugu HTTPS bidez.  
Wiki honetan azaldu da nola instalatu Apache, moduluek aktibatu (`rewrite`, `ssl`), zertifikatu autofirmatuak sortu eta Virtual Hosts konfiguratu.  

- Frontend webgunea denek ikusi dezakete (`www.talde3.edu`).  
- Backend webgunea soilik frontend IP-tik sar daiteke (`192.168.202.162`).  
- HTTP konexio guztiak HTTPS-ra automatikoki bideratzen dira.  
- Virtual Host bakoitzak bere logak eta zertifikatuak ditu.

---

## ✅ Laburpena

Wiki honek zerbitzariaren segurtasuna eta erabilera kudeatzeko oinarrizko gida bat eskaintzen du.  
- SSH: segurtasuna giltza publikoekin eta baimen egokiekin.  
- FTPS: fitxategien transferentzia seguruak eta kontrolatutako sarbidea.  
- Apache HTTPS: web aplikazioak seguru zerbitzatzeko konfigurazio osoa.  

Hasiera hau gida nagusi gisa balio du, eta atal bakoitza klik eginez xehetasun gehiago ikusi daitezke.