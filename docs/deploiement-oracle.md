# Déploiement sur un VPS Oracle Cloud (Always Free)

Ce guide installe le bot (WAHA + bot, via Docker Compose) sur une machine virtuelle gratuite
d'Oracle Cloud. Durée : environ 1 h la première fois.

**Résultat** : une machine Ubuntu qui fait tourner les deux conteneurs 24 h/24, redémarre seule,
et n'expose rien sur Internet à part SSH.

**Machine utilisée** (12/12/2026) : la petite **VM.Standard.E2.1.Micro** (processeur AMD, 1 Go de
mémoire), car la machine ARM (Ampere A1) est restée introuvable à Paris (« Out of capacity »
pendant des jours). Les deux sont gratuites ; ce guide décrit les deux.
Mesuré : WAHA ≈ 300 Mo, bot ≈ 120 Mo, système + Docker ≈ 250 Mo → ça tient dans 1 Go, avec
2 Go de mémoire de secours sur le disque (« swap », phase 4).

Prérequis sur le PC (Windows 10/11) : PowerShell, qui contient déjà `ssh` et `scp`.

---

## Phase 1 — Compte Oracle et garde-fous

1. **Créer le compte** sur https://www.oracle.com/cloud/free/ (« Start for free »).
   - Une carte bancaire est demandée pour vérifier l'identité (une petite autorisation, remboursée).
   - **Région d'origine (« Home Region »)** : elle est **définitive**. Prendre une région proche,
     par exemple France Central (Paris), France South (Marseille) ou Germany Central (Frankfurt).
2. **Passer en « Pay As You Go »** (recommandé) : menu ☰ → *Billing & Cost Management* →
   *Upgrade and Manage Payment*.
   - Ça reste **gratuit** tant qu'on reste dans les limites Always Free.
   - Pourquoi : Oracle peut récupérer une machine gratuite jugée inactive sur un compte
     gratuit, pas sur un compte Pay As You Go. Ces comptes obtiennent aussi plus facilement
     des machines ARM quand la région est saturée.
3. **Alerte de budget à 1 €** : menu ☰ → *Billing & Cost Management* → *Budgets* →
   *Create Budget*.
   - Cible : le compartiment racine (« root »), montant mensuel : **1**.
   - Règle d'alerte : type *Actual spend*, seuil **1 %** (soit 0,01 €), e-mail = ton adresse.
   - → au moindre centime facturé, tu reçois un e-mail.

⚠️ Pour rester à 0 € : ne créer **que** ce que décrit ce guide (une machine **E2.1.Micro** ou
**Ampere A1**, un disque de démarrage de 50 Go). Pas de base de données, pas de répartiteur de charge,
pas de disque supplémentaire.

---

## Phase 2 — Clé SSH (sur le PC)

SSH est le moyen de se connecter à la machine à distance, en ligne de commande. On s'identifie
avec une **paire de clés** plutôt qu'un mot de passe : la clé **privée** reste sur le PC (ne
jamais la partager), la clé **publique** est donnée à Oracle.

Dans PowerShell :

```powershell
ssh-keygen -t ed25519 -C "vps-benevoles" -f $HOME\.ssh\vps_benevoles
# (une phrase de passe est conseillée ; Entrée pour aucune)
Get-Content $HOME\.ssh\vps_benevoles.pub   # la clé PUBLIQUE, à copier à la phase 3
```

---

## Phase 3 — Créer la machine

Menu ☰ → *Compute* → *Instances* → **Create instance**.

| Réglage | Valeur |
|---|---|
| Name | `bot-benevoles` |
| Image | **Canonical Ubuntu 24.04** (bouton *Change image*) ; pour la petite machine, **Canonical Ubuntu 24.04 Minimal** (allégée : plus de mémoire pour le bot) |
| Shape | *Change shape* → **Specialty and previous generation** → **VM.Standard.E2.1.Micro** (taille fixe) ; ou → **Ampere** → **VM.Standard.A1.Flex**, **1 à 2 OCPU, 6 à 12 Go**. « Always Free-eligible » doit être affiché |
| Networking | Choisir un réseau (VCN) qui a un **sous-réseau public** (le créer avant avec *Networking → Virtual cloud networks → Start VCN Wizard* si l'option d'adresse publique est grisée), et **attribuer une adresse IPv4 publique** |
| Add SSH keys | *Paste public keys* → coller la clé publique de la phase 2 |
| Boot volume | Taille par défaut (≈ 50 Go) |

Puis **Create**. Au bout de 1 à 2 minutes, l'état passe à *Running* : noter l'**adresse IP
publique** affichée.

- Le gratuit Ampere va jusqu'à 4 OCPU et 24 Go au total ; le gratuit E2.1.Micro, jusqu'à 2 machines.
- Erreur **« Out of capacity »** : fréquente sur les machines gratuites, surtout ARM. Il faut
  réessayer jusqu'à ce qu'une place se libère (parfois des jours). Un script PowerShell qui
  redemande la machine toutes les 90 s avec l'outil `oci` (Oracle CLI) a servi ici ; il est
  gardé hors du dépôt, avec la configuration Oracle (`$HOME\.oci\`).
- **Clé SSH avec phrase de passe : la noter** (gestionnaire de mots de passe). Une phrase oubliée
  ne se réinitialise pas : il faut une nouvelle clé et une nouvelle machine.
- Le pare-feu par défaut n'ouvre que le **port 22 (SSH)** : c'est exactement ce qu'il faut.
  N'ouvrir **aucun** autre port.

---

## Phase 4 — Se connecter et installer Docker

Depuis PowerShell (remplacer `IP` par l'adresse publique) :

```powershell
ssh -i $HOME\.ssh\vps_benevoles ubuntu@IP
```

Repère : une invite `PS C:\…` = le PC ; une invite `ubuntu@…:~$` = la machine.

Puis, **sur la machine** :

```bash
# Mémoire de secours (swap) de 2 Go, utilisée seulement en dernier recours.
# Indispensable sur la petite machine (1 Go) ; sans danger sur l'ARM.
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swap.conf && sudo sysctl -p /etc/sysctl.d/99-swap.conf

# Mises à jour du système + outils absents de l'image « Minimal » (5 à 10 min sur la petite machine)
sudo apt update && sudo apt upgrade -y
sudo apt install -y git nano curl unattended-upgrades

# Docker (script officiel) + droit d'utiliser docker sans sudo
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker ubuntu
sudo reboot   # prend en compte le nouveau noyau Linux et le droit docker
```

Attendre 1 minute (« Connection refused » = pas encore redémarrée), se reconnecter, puis vérifier :

```bash
docker compose version; free -m; swapon --show; df -h /
```

Les mises à jour de sécurité d'Ubuntu s'installent automatiquement (paquet
`unattended-upgrades`, actif par défaut).

---

## Phase 5 — Installer le bot

**Sur la machine** :

```bash
git clone https://github.com/Rayane-94/Asso_Planning_benevoles.git
cd Asso_Planning_benevoles
mkdir -p secrets
```

(Pour tester une branche pas encore fusionnée : `git clone -b nom-de-la-branche …`. Si le dépôt
est privé, `git clone` demande un identifiant : utiliser un *personal access token* GitHub en
lecture seule comme mot de passe.)

**Depuis le PC** (PowerShell, à la racine du projet), copier les deux secrets :

```powershell
scp -i $HOME\.ssh\vps_benevoles .env ubuntu@IP:~/Asso_Planning_benevoles/.env
scp -i $HOME\.ssh\vps_benevoles secrets\compte-service.json ubuntu@IP:~/Asso_Planning_benevoles/secrets/
```

**Sur la machine**, adapter le `.env` si besoin (`nano .env`, Ctrl+O pour enregistrer, Ctrl+X pour quitter) :
- machine **ARM** seulement : ajouter `WAHA_IMAGE=devlikeapro/waha:gows-arm-2026.10.1`
  (la petite machine E2.1.Micro est un processeur de PC classique : rien à ajouter) ;
- **supprimer** (ou commenter) la ligne `WAHA_WEBHOOK_URL=…` du mode développement, si elle est
  présente. (`WAHA_URL` peut rester : Docker la remplace par `http://waha:3000`.)

Puis protéger les secrets et démarrer (premier lancement : 5 à 15 min sur la petite machine,
le temps de télécharger WAHA, 2 Go, et de construire le bot) :

```bash
chmod 600 .env
chmod 644 secrets/compte-service.json   # lisible par le conteneur du bot (utilisateur « node »)
docker compose up -d --build
```

> ⚠️ **Un seul bot à la fois pour un même numéro WhatsApp** : arrêter le bot du PC
> (`docker compose down` sur le PC) avant de démarrer celui du VPS.

---

## Phase 6 — Connecter WhatsApp (QR code) par tunnel SSH

Le tableau de bord WAHA n'est **pas** ouvert sur Internet. On y accède par un **tunnel SSH** :
le port 3001 du PC est relié, de façon chiffrée, au port 3001 de la machine.

Depuis le PC (**pas** depuis la machine : nouvelle fenêtre PowerShell) :

```powershell
ssh -i $HOME\.ssh\vps_benevoles -L 3001:localhost:3001 ubuntu@IP
```

Tant que cette fenêtre reste ouverte, ouvrir sur le PC : http://localhost:3001/dashboard
(identifiant `admin`, mot de passe `WAHA_DASHBOARD_PASSWORD`), puis scanner le QR code avec le
téléphone du bot (WhatsApp → *Appareils connectés* → *Connecter un appareil*).

Session **FAILED** : normal si le QR code n'a pas été scanné à temps (WAHA abandonne au bout d'un
moment). Bouton 🔄 *Restart* de la session, attendre *SCAN_QR_CODE*, puis 📷 et scanner vite
(le code change toutes les ~20 s).

Changer de numéro plus tard : bouton *Logout* de la session, puis scanner avec le nouveau téléphone.

Si le PC avait déjà une session WAHA pour ce numéro, la supprimer dans WhatsApp
(*Appareils connectés*) pour ne garder que celle du VPS.

---

## Phase 7 — Vérifications

```bash
docker compose ps            # waha : Up ; bot : Up (healthy)
docker compose logs -f bot   # « Bot démarré », puis « WhatsApp connecté »
free -h                      # mémoire utilisée
```

Dans le Sheet, l'onglet **État du bot** doit être 🟢 et « Dernier passage » doit avancer
chaque minute. Faire enfin un test réel : une action, « Annoncer maintenant », un vote.

Puis : faire une **première sauvegarde** (voir « Sauvegarde » ci-dessous) et installer la
**Sentinelle** dans le Sheet ([sentinelle.md](sentinelle.md)) pour être prévenu par e-mail si la
machine s'arrête.

---

## Au quotidien

| Je veux… | Commande (sur la machine, dans `~/Asso_Planning_benevoles`) |
|---|---|
| Voir les logs du bot | `docker compose logs -f bot` |
| Mettre à jour le bot | `bash outils/mettre-a-jour.sh` |
| Sauvegarder (session WhatsApp + état) | `bash outils/sauvegarder.sh` |
| Restaurer une sauvegarde | `bash outils/restaurer.sh sauvegardes/sauvegarde-….tgz` |
| Redémarrer | `docker compose restart` |
| Lancer un script | `docker compose run --rm bot npm run installer-sheet` |

**Mise à jour** : `mettre-a-jour.sh` fait `git pull`, reconstruit le bot, attend qu'il soit
« healthy » puis supprime les anciennes images. Coupure de quelques secondes ; la session
WhatsApp n'est pas touchée.

---

## Sauvegarde de la session WhatsApp

La sauvegarde évite de rescanner le QR code si la machine est perdue ou réinstallée. Elle est
**manuelle** : la faire après l'installation (phase 7), puis avant toute opération risquée
(réinstallation, changement de machine) et de temps en temps (une fois par mois).

1. **Sur la machine** : `bash outils/sauvegarder.sh` (WAHA et le bot sont coupés ~15 s).
   Le fichier est créé dans `sauvegardes/` ; les 5 plus récentes sont gardées.
2. **Rapatrier sur le PC** (PowerShell, à la racine du projet) — une sauvegarde restée sur la
   machine ne sert à rien si la machine est perdue :

   ```powershell
   mkdir sauvegardes -Force
   scp -i $HOME\.ssh\vps_benevoles "ubuntu@IP:~/Asso_Planning_benevoles/sauvegardes/*.tgz" sauvegardes\
   ```

⚠️ Une sauvegarde **donne accès au compte WhatsApp** du bot : ne jamais la commiter (le dossier
`sauvegardes/` est ignoré par Git), ni l'envoyer par e-mail ou messagerie.

**Restaurer** (nouvelle machine, par ex.) : installer le bot jusqu'à la phase 5 **sans** scanner
le QR code, copier le fichier sur la machine (`scp` dans l'autre sens), puis
`bash outils/restaurer.sh sauvegardes/sauvegarde-….tgz` (demande de taper OUI).
- Une session ne doit tourner qu'à **un seul endroit** : arrêter l'ancienne machine d'abord.
- Prendre la sauvegarde **la plus récente**. Si WhatsApp a déconnecté la session entre-temps,
  le tableau de bord WAHA redemande le QR code : le rescanner (phase 6).
