
# Mini lab 01 — Accesso SSH da WSL a Ubuntu Server

**Obiettivo:** accedere da Ubuntu su WSL a una VM Ubuntu Server su VirtualBox ed eseguire comandi da remoto.

## Configurazione

- **Client:** Ubuntu su WSL, in Windows.
- **Server:** Ubuntu Server su VirtualBox.
- **Rete:** scheda NAT per l’accesso a Internet e scheda Solo host per la connessione SSH.

## Problemi incontrati e soluzioni

**1. La VM aveva solo un indirizzo NAT.** Con `ip -br addr` ho trovato `10.0.2.15` sulla scheda `enp0s3`. Con la configurazione NAT predefinita di VirtualBox non potevo raggiungere direttamente quell’indirizzo da WSL. Ho aggiunto una seconda scheda in modalità solo host e usato il suo indirizzo IP per la connessione.

**2. SSH restituiva `Connection refused`.** Nella VM ho aggiornato l’elenco dei pacchetti, installato OpenSSH Server e abilitato il servizio:

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

## Risultato

Ho riprovato da WSL e sono riuscito ad accedere alla VM:

```bash
ssh ubuntuserver@192.168.56.101
```

**Cosa ho imparato:** avere un indirizzo IP raggiungibile non basta. Per accettare una connessione SSH, il server deve anche avere un servizio in ascolto sulla porta prevista, in questo caso la 22.
