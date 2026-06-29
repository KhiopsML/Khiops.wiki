# Périmètre du test

## Application standalone

Il s'agit de réaliser un test rapide des packages sur :

- Windows
- Linux Rocky
- Linux Debian/Ubuntu

L'idée est de lancer la GUI et de faire un petit test (mode Adult).

## Python

Il faut vérifier l'installation en effectuant un petit test, par exemple avec `khiops.core.api.get_khiops_version()`, qui semble suffisant.

Plateformes concernées :

- Windows
- Linux Rocky
- Linux Debian/Ubuntu
- macOS

# Installation

## Avec pip

Une nouveauté : les packages Python Khiops dépendent désormais de `khiops-core`, qui contient les binaires de Khiops.  
Il n'est donc plus nécessaire d'installer l'application Khiops séparément.

Commande d'installation :

```bash
pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple "khiops[s3,gcs,azure]==11.0.1.0rc2"
```
Les drivers ne sont pas installés automatiquement. Pour les ajouter :
```bash
pip install -i https://test.pypi.org/simple/ khiops-driver-gcs
pip install -i https://test.pypi.org/simple/ khiops-driver-s3
pip install -i https://test.pypi.org/simple/ khiops-driver-azure
```

## conda
```bash
conda install -c conda-forge/label/rc  khiops=11.0.1.0rc.2
```
les drivers :
```bash
conda install conda-forge::khiops-driver-gcs
conda install conda-forge::khiops-driver-s3
conda install conda-forge::khiops-driver-azure
```

## Installations standard
 tout est ici https://github.com/KhiopsML/khiops/releases/tag/11.0.1-rc.2

# Qui ?

- Nicolas : conda sur Linux (lequel ?)
- Marc : pip et installeur sur windows
- Vladimir : test installeurs sur rocky et ubuntu
- Bruno : pip et conda sur Mac

Les test prévus sont notés par des "?". Je mettrai OK ou KO suivant le résultat.

os     | pip | conda | standalone 
--     | --  |--     |--
rocky  |     |       | OK 9
ubuntu |     |       | OK 26.04 arm & amd
mac    |  OK  |  OK    | /
windows|  **KO**  |       | OK

N'hésitez pas à vous manifester si vous pouvez tester quelque chose : il reste des cases vides dans la matrice.

# bilan provisoire
- problème d'installation avec pip sur windows en dehors d'un environnement. _En cours de fix_
- problème d'installation avec conda sur windows. L'utilisateur n'a pas les droits d'utiliser conda.
- issues sur la doc:
  - https://github.com/KhiopsML/khiops-doc/issues/231
