# 1. Réplication dans MongoDB

La réplication dans MongoDB consiste à créer plusieurs copies synchronisées des données sur différents serveurs afin d’assurer :

- Haute disponibilité
- Tolérance aux pannes
- Sécurité des données
- Distribution de la charge en lecture

## Fonctionnement général

MongoDB utilise un système appelé Replica Set.

Un Replica Set contient généralement :

### Primary
- Serveur principal.
- Gère toutes les écritures.
- Réplique les données vers les secondary.

### Secondary
- Reçoivent la copie des données depuis le primary.
- Peuvent servir des lectures.
- Peuvent devenir primary en cas de panne du primary.
- Interdiction d’écrire afin éviter les divergences de données

### Arbiter (pas obligatoire)
- Ne stocke pas de données.
- Participe uniquement au vote pour élire un nouveau primary.
- Utilisé pour garantir un nombre impair de nœuds (utile pour les votes).

## Mécanisme de réplication

- Le primary écrit un oplog (un journal des opérations).
- Les secondary lisent cet oplog et rejouent les opérations pour rester synchronisés.

## Gestion des pannes

Dans le cas d'une panne où le primary devient indisponible :

1. Les secondary détectent la panne.
2. il y a une élection automatique qui est lancée.
3. Un secondary devient le nouveau primary.

Le cluster peut donc continuer de fonctionner sans qu'il n'y ait eu d'intervention humaine.

## Les avantages de la réplication

| Avantage | Description |
|---------|-------------|
| Haute disponibilité | Le service reste actif même en cas de panne d’un nœud |
| Redondance | Plusieurs copies des données sont conservées |
| Scalabilité en lecture | Les secondary peuvent traiter des lectures |
| Récupération automatique | Un nouveau primary est élu automatiquement |

## Exemple simple

Un Replica Set à 3 nœuds :
- 1 Primary
- 2 Secondary

#### Initialiser le Replica Set : 

```bash
  mongo --port 27017
  rs.initiate()
```
#### Ajouter les secondaires : 

```bash
rs.add("localhost:27018")
rs.add("localhost:27019")
```
Pour retirer : 
```bash
rs.remove("host:port")
```
#### Vérifier l'état : 

```bash
rs.status()
```

Si le primary tombe → un secondary est élu primary si il y a une majorité. Sinon, le Replica Set devient read-only. Un moyen d'assurer une majorité est d'avoir un nombre impair de noeuds.

On peut également forcer le basculement :
```bash
rs.stepDown()
```

### SlaveDelay 

réer une réplique en retard volontaire → utile pour :

- récupération après erreurs logiques,

- protection contre suppressions accidentelles.

```bash
cfg = rs.conf()
cfg.members[i].slaveDelay = 120
rs.reconfig(cfg)
```
### Secondary caché

Utile pour :

- serveurs dédiés à l’analyse,

- sauvegardes,
sans perturber les clients

```bash
cfg = rs.conf()
cfg.members[i].hidden = true
cfg.members[i].priority = 0
rs.reconfig(cfg)
```

## Commandes supplémentaires :

```bash
rs.freeze()
```
Empêche un nœud de devenir Primary pendant un nombre donné de secondes. Utile pour maintenance.

```bash
rs.status()
rs.printReplicationInfo()
```
Permet de surveiller la réplication en temps réel.

```bash
rs.printSecondaryReplicationInfo()
```
Permet de vérifier la latence de réplication.