# Ansible-Automatisierung für das K3s-Lab

## Zweck

Die Rolle `loadbalancer` provisioniert eine openSUSE-VM als
HAProxy-/Keepalived-Loadbalancer.

## Voraussetzungen

- openSUSE
- Python 3
- SSH-Zugang
- sudo-Berechtigung
- Host-Only-Netzwerkinterface
- Ansible auf dem Control-Node
- Ansible-Collection `ansible.posix`

## Benötigte Collection installieren

    ansible-galaxy collection install ansible.posix

Alternativ können die benötigten Collections über die Datei
`requirements.yml` installiert werden:

    ansible-galaxy collection install -r requirements.yml

## Verbindung prüfen

    ansible all -m ping --ask-vault-pass

## Test-Loadbalancer provisionieren

    ansible-playbook \
      playbooks/configure-loadbalancer-test.yml \
      --ask-become-pass \
      --ask-vault-pass

## Bestehende Loadbalancer prüfen

Zuerst sollte der Backup-Loadbalancer `lb2` im Check-Modus geprüft werden:

    ansible-playbook \
      playbooks/configure-loadbalancers.yml \
      --limit lb2 \
      --check \
      --diff \
      --ask-become-pass \
      --ask-vault-pass

Danach kann die Rolle wirklich auf `lb2` angewendet werden:

    ansible-playbook \
      playbooks/configure-loadbalancers.yml \
      --limit lb2 \
      --ask-become-pass \
      --ask-vault-pass

Erst nach erfolgreicher Prüfung von `lb2` sollte `lb1` bearbeitet werden.

## Test-Loadbalancer

Die Test-VM verwendet:

- Hostname: `lb-test`
- IP-Adresse: `192.168.56.115`
- Test-VIP: `192.168.56.116/24`
- Interface: `enp0s8`

Die produktive Lab-VIP `192.168.56.107/24` wird von der Test-VM
nicht verwendet.

## Von der Rolle verwaltete Komponenten

- HAProxy
- Keepalived
- Firewalld
- SELinux-Zustand für das Lab
- HAProxy-Konfiguration
- Keepalived-Konfiguration
- VRRP-Freigabe
- TCP-Ports 80, 443, 6443 und 8404

## Sicherheit

- Keine privaten SSH-Schlüssel in Git speichern.
- Das Keepalived-Passwort liegt verschlüsselt in Ansible Vault.
- Das Vault-Passwort selbst wird nicht versioniert.
- Unbereinigte Referenzkonfigurationen werden nicht hochgeladen.
- Vor Änderungen an den Loadbalancern sollte `--check --diff`
  verwendet werden.
