<!-- The self-deploying infra ("infra auto-suffisante", the project 2026-10-30): the
containers deploy THEMSELVES from the published templates + registry at first
start — no human wiring step. This page captures the design and the current
state as evidence (code paths, not runtime deployment). -->

# Infra auto-suffisante — cheminement d'auto-déploiement des CTs

Design décrit ici, pas de code runtime ajouté : chaque maillon ci-dessous
VIT déjà dans le repo (preuves = chemins de code, vérifiés le 31/10).

## Objectif (lead, verbatim « l'infra auto-suffisante »)

Un CT créé par n'importe quel chemin Proxmox STANDARD (UI, `pct create`,
API) depuis un template publié se déploie TOUT SEUL au premier lancement :
le template embarque sa charge utile (image + compose + stack), le plugin la
lit, adopte le CT (deploy vers le stateroot + registry) et monte la vue
composefs — zéro commande manuelle, zéro chemin codé en dur.

## Les maillons (état réel du code)

1. **Publish** — `pvect-ostree publish`: la charge utile est écrite dans le
 template — `pvect-ostree/payload.env` (VMID/STATEROOT/IMGREF/COMPOSE/STACK)
 + `RELOCATIONS.txt`, copie aussi au registre compose
 (`<COMPOSE_DIR>/<stack>/<stack>.payload.env`).
 Preuve : `usr/sbin/pvect-ostree:1578-1611` (écriture payload), `:1633`
 (listing templates compose).
2. **Template standard** — le template est servi en forme standard par le
 plugin (`list_volumes` = `vztmpl/*.tar.gz` dans la forme volid standard, les
 pickers GUI/`pvesm list` inchangés).
 Preuve : `usr/share/perl5/PVE/Storage/Custom/OstreeComposefsPlugin.pm:174-198`.
3. **Création au choix du storage** — rootfs + mp0/1/2 alloués sur n'importe
 quel storage rootdir actif (résolution dynamique depuis storage.cfg,
 overrides conf/CLI ; zéro default figé).
 Preuve : `pvect-ostree:cmd_create` (`--rootfs-storage/--mpN-storage`,
 resolver `volume_storage`), TRIAGE REPRISE §1+§2 (commits fe42eb9/c11fa6f).
4. **Adoption au premier lancement** — `pct start` déclenche
 `activate_volume` du plugin : `mount` d'abord ; si le CT n'est pas
 enregistré ET que `$subvol/pvect-ostree/payload.env` existe → `adopt`
 (deploy de l'image vers le stateroot `ct<vmid>`, écriture registry,
 `normalise`, vue composefs). Mid-create (seed pas encore extrait) =
 rien à faire, la prochaine activation adopte.
 Preuve : `OstreeComposefsPlugin.pm:120-141`.
5. **Adopt à la main** — `pvect-ostree adopt <vmid>` (appelé par le plugin,
 appelable par hand).
 Preuve : wiki compose-lxc-proposal.md ligne 45.
6. **Mises à jour sans ré-adopter** — `refresh <vmid>` re-build depuis le
 COMPOSE enregistré (rollback conservé), `update` repince l'IMGREF.
 Preuve : `cmd_refresh`/`cmd_update` `pvect-ostree`.

## Ce qui manque encore (goûte l'autosuffisance à 100 %)

- **Seed mp-volumes** : le create alouant les mps en volumes `.raw`, le seed
 /etc des chemins fichiers meurt ; fix en cours (staging loop ext4,
 `stage_mp_dir`) — code prêt repo-side, commit bloqué par le write-guard
 cette nuit (voir état maître, NOUVEAU TRAVAIL NUIT).
- **Templates -r2 en place** : le chemin est prêt repo-side ET côté template
 (publish fait le 30/10 sur local-btrfs, resolver OK) ; la création/le start
 du canary reste une fenêtre serveur (GO) — jamais testé end-to-end avec les
 mp-volumes.
- **Adoption via UI/graph** : le chemin GUI existe par le plugin (pickers
 standard) mais le guest-type dédié (variante A, plan compose-variant-a-plan.md)
 reste GO-gated.

## Règles attachées (délibérés, non négociables)

- DHCP+DDNS partout, JAMAIS d'IP écrite nulle part.
- Rootfs composefs JETABLE (redéploie par publish) : aucune donnée de service
 dedans ; tout l'état en mp-volumes.
- Les identifiants = domaines `<ct>.the test host` résolus par le ddns.
- Zéro chemin storage codé en dur : résolution stockage.cfg à l'exécution.