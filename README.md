<h2><img src="./assets/server-hardening-lab.svg" alt="" width="40" align="absmiddle" />&nbsp;&nbsp;Server Hardening Lab</h2>

**Praktische Übungen und Anleitungen zur Absicherung von Linux-Servern**

Aus einem frischen Ubuntu Server wird ein abgesicherter Server: SSH nur mit Schlüssel auf Port 2222, Firewall, Fail2Ban und laufende Prüfung mit Auditd und Lynis.

### So funktioniert’s

- `vagrant up` startet eine VM, die Ansible von selbst absichert.
- Benutzer und Gruppen haben getrennte Rechte, zum Beispiel `sysadmins` und `devs`.
- Lynis prüft danach, wie gut der Server abgesichert ist.

### Installation

```bash
git clone https://github.com/notflask/server-hardening-lab.git
cd server-hardening-lab
vagrant up
```

Du brauchst Vagrant und VirtualBox.

[Anleitung](docs/ANLEITUNG.md) · [Ansible-Playbook](ansible/playbook.yml) · [Configs](configs/)
