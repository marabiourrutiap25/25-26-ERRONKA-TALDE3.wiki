"
# 🔐 SSH konfigurazioa eta erabiltzaileak

## 1️⃣ OpenSSH zerbitzaria instalatu

```bash
sudo apt update
sudo apt install openssh-server -y
```

> OpenSSH zerbitzaria instalatzen dugu, hau da gure Ubuntu zerbitzarian SSH bidez konektatzeko beharrezkoa.

---

## 2️⃣ SSH konfigurazio fitxategia editatu

```bash
sudo nano /etc/ssh/sshd_config
```

### sshd_config azalpena

```text
PermitRootLogin no
PasswordAuthentication yes
PubkeyAuthentication no
ChallengeResponseAuthentication no
AuthorizedKeysFile      .ssh/Authorized_key
MaxStartups 2
MaxSessions 2
ClientAliveInterval 300
ClientAliveCountMax 0
```

> Lerro bakoitza azalduz:  
> - `PermitRootLogin no` → Root erabiltzaileak ezin du SSH bidez sartu.  
> - `PasswordAuthentication yes` → Hasieran pasahitz bidezko autentikazioa baimenduta dago.  
> - `PubkeyAuthentication no` → Hasieran ez da gako publiko bidez autentikazioa erabiliko.  
> - `ChallengeResponseAuthentication no` → Ez da challenge-response motako autentikaziorik erabiliko.  
> - `AuthorizedKeysFile .ssh/Authorized_key` → Non dauden erabiltzailearen gako publikoak.  
> - `MaxStartups 2` → Saio hasiera gehieneko kopurua, segurtasun arrazoiengatik.  
> - `MaxSessions 2` → SSH saio paralelo gehieneko kopurua per konexio.  
> - `ClientAliveInterval 300` → Zerbitzariak bezeroari 300 segunduro ping bidaliko dio.  
> - `ClientAliveCountMax 0` → Bezeroak erantzuten ez badu, zerbitzaria berehala deskonektatuko du.

---

## 3️⃣ SSH zerbitzaria berrabiarazi

```bash
sudo systemctl stop ssh
sudo systemctl start ssh
```

> Zerbitzaria gelditu eta berrabiarazten dugu konfigurazio berriarekin.

---

## 4️⃣ Windows-en SSH gako bat sortu

```cmd
ssh-keygen -t ed25519 -C "t3@192.168.201.53"
```

> Windows-eko makina pertsonalean SSH gako bat sortzen dugu (`id_ed25519` eta `id_ed25519.pub`).

---

## 5️⃣ Gakoa zerbitzarira kopiatzea

```cmd
scp C:/Users/Ikasle/.ssh/id_ed25519.pub t3@192.168.201.53:/home/t3/.ssh/
```

> Sortutako gako publikoa `t3` erabiltzailearen `.ssh` karpetara kopiatzen dugu SCP bidez.

---

## 6️⃣ Ubuntu-n gakoa prestatu

```bash
sudo mv /home/t3/.ssh/id_ed25519.pub /home/t3/.ssh/Authorized_key
sudo chmod 700 /home/t3/.ssh
sudo chmod 600 /home/t3/.ssh/Authorized_key
```

> `.ssh` karpeta 700 baimenekin eta `Authorized_key` 600 baimenekin. Segurtasuna bermatzen da.

---

## 7️⃣ `backuser` erabiltzailea sortu eta `.ssh` karpeta prestatu

```bash
sudo adduser backuser
sudo mkdir -p /home/backuser/.ssh
sudo chmod 700 /home/backuser/.ssh
sudo chown backuser:backuser /home/backuser/.ssh
```

> `backuser` erabiltzailea sortzen dugu backend-a igotzeko, eta `.ssh` karpeta sortu eta baimenak ezarri.

---

## 8️⃣ `t3`-tik gakoa kopiatu `backuser`-era

```bash
sudo cat /home/t3/.ssh/Authorized_key >> /home/backuser/.ssh/Authorized_key
sudo sort -u /home/backuser/.ssh/Authorized_key -o /home/backuser/.ssh/Authorized_key
sudo chmod 600 /home/backuser/.ssh/Authorized_key
sudo chown backuser:backuser /home/backuser/.ssh/Authorized_key
```

> `t3`-ko gako publikoak `backuser`-era gehitzen dira, baimenak eta jabea egokituta. `t3`-ko fitxategia ez da ezabatzen.

---

## 9️⃣ SSH konfigurazioa eguneratu `backuser` eta gakoekin

```bash
sudo nano /etc/ssh/sshd_config
```

```text
PasswordAuthentication no
PubkeyAuthentication yes
```

```bash
sudo systemctl restart ssh
sudo systemctl status ssh
```

> Orain `backuser` eta `t3` erabiltzaileek gako publikoarekin sartuko dira, pasahitzik gabe. Zerbitzaria berrabiarazten dugu aldaketak aplikatzeko.

---

## 🔟 SSH bidez konektatu

```bash
ssh -i ~/.ssh/id_ed25519 t3@192.168.201.53
ssh -i ~/.ssh/id_ed25519 backuser@192.168.201.53
```

> Zerbitzarira segurtasunez sartzeko, pasahitzik gabe.

---

## ✅ Laburpena

```text
- Root erabiltzaileak ezin du SSH bidez sartu.
- Hasieran pasahitza baimenduta, gero gako publikoa bakarrik.
- `t3` eta `backuser` erabiltzaileek gako publikoei esker sartuko dira.
- `.ssh` karpeta eta `Authorized_key` fitxategiaren baimenak zuzendu dira.
- SCP edo `ssh-copy-id` erabiliz klabeak kudeatu dira.
```
