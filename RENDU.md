# Rendu d'évaluation MLOps — Assistant de Polytechnique Sousse

**Étudiante :** Oumayma Kammoun  
**Classe :** 5e année cycle ingénieur — Data Science & IA  
**Projet :** LLM Lab — Déploiement et gestion des versions de modèles sur AWS  
**Dépôt :** [kammounoumayma/llm-lab](https://github.com/kammounoumayma/llm-lab)  
**Période des manipulations :** 21–24 décembre 2026  
**Choix de l'évaluation 2 :** voie B (modèle fourni par l'enseignant).

## Sommaire

- [Étape 1 — Repartir de zéro](#étape-1--repartir-de-zéro)
- [Étape 2 — Lab 4 : CloudFormation](#étape-2--lab-4--cloudformation)
- [Étape 3 — Lab 5 : CI/CD](#étape-3--lab-5--cicd)
- [Étape 4 — Lab 6 : Fine-tuning](#étape-4--lab-6--fine-tuning)
- [Étape 5 — Lab 7 : RAG](#étape-5--lab-7--rag)
- [Évaluation 1 — Parties 1 à 5](#évaluation-1--parties-1-à-5)
- [Évaluation 2 — Parties 6 et 7](#évaluation-2--parties-6-et-7)
- [Évaluation 3 — Parties 8 et 9](#évaluation-3--parties-8-et-9)
- [Bonus et bilan](#bonus-et-bilan)

## Objectif et architecture

Le projet consiste à construire un assistant spécialisé sur Polytechnique Sousse, à le déployer sur EC2 avec CloudFormation et Docker, puis à automatiser le déploiement de son application et de ses modèles. Le RAG enrichit les réponses avec des connaissances documentaires actualisables.

```mermaid
flowchart LR
  A[Commit GitHub] --> B[CI : pytest]
  B -->|Tests réussis| C[CD : runner EC2]
  C --> D[ECR : image de l'application]
  S[S3 : registre des modèles GGUF] --> E[Téléchargement et SHA-256]
  C --> E
  E --> F[Ollama : modèle versionné]
  D --> G[Docker Compose : application FastAPI]
  F --> G
  K[Connaissances Markdown] --> G
  G --> H[Interface web et API health]
```

---

## Étape 1 — Repartir de zéro

Les anciennes ressources du laboratoire ont été nettoyées avant de créer la nouvelle infrastructure. La vérification CloudShell montre que l'ancienne pile n'existe plus et que la liste des dépôts ECR est vide à ce moment-là.

**Vérification du nettoyage dans CloudShell**

![Vérification du nettoyage dans CloudShell](captures/01-nettoyage.webp)

---

## Étape 2 — Lab 4 : CloudFormation

L'infrastructure a été déclarée dans `infra/stack.yaml` et déployée avec CloudFormation. La pile crée une instance EC2 (type par défaut `t3.large`), un groupe de sécurité HTTP (port 80), un disque de 30 Gio gp3 et utilise le profil IAM `LabInstanceProfile`. Le script UserData automatise l'installation de Docker, le clonage du dépôt, la construction de l'image et le téléchargement du modèle Ollama.

Le dépôt d'images ECR est nommé `llm-app`, en région `us-east-1`.

### Preuves

Sorties `InstanceId` et `Url` renvoyées par `aws cloudformation describe-stacks` :

**Sorties CloudFormation**

![Sorties CloudFormation](captures/02-cloudformation-sorties.webp)

L'interface répond à une question avec le modèle généraliste `llama3.2:3b`. La capture conserve le titre hérité de l'interface initiale. Le modèle répond en 26,1 s ; sa réponse démontre le fonctionnement du service, sans garantir l'exactitude de toutes ses affirmations (CloudFormation accepte notamment YAML et JSON).

**Première réponse de l'assistant sur EC2**

![Première réponse de l'assistant sur EC2](captures/03-cloudformation-chat.webp)

### Questions de synthèse

1. **Pourquoi aucun rôle IAM n'est créé ?** Dans Learner Lab, les permissions sont limitées. L'instance réutilise le rôle et le profil préexistants fournis par l'environnement plutôt que de créer de nouveaux rôles.
2. **À quoi sert NoEcho ?** Cette option masque le paramètre dans certains affichages CloudFormation ; elle ne chiffre pas le code d'accès et ne le protège pas dans le fichier `/opt/llm/.env`, dans UserData ou dans des journaux qui l'imprimeraient. Il ne doit jamais être ajouté au dépôt.
3. **Deux avantages de CloudFormation :** une infrastructure reproductible et versionnable ; moins d'erreurs manuelles grâce à un déploiement automatisé.
4. **Pourquoi la boucle d'attente Ollama ?** `until docker compose exec -T ollama ollama list; do sleep 2; done` attend que le service réponde avant de télécharger le modèle. Cela évite une erreur de démarrage prématuré.

---

## Étape 3 — Lab 5 : CI/CD

Le workflow `.github/workflows/ci-cd.yml` exécute d'abord les tests sur un runner GitHub, puis déploie sur l'exécuteur auto-hébergé EC2. Le job `deploy` dépend de `test`.

- Initialisation : commit `779c635`.
- Personnalisation du titre : commit `ac41a15`.
- Erreur volontaire : commit `f960cfb`, limite passée de 4 000 à 400 000 caractères ; le test échoue et le déploiement est ignoré.
- Correction : commit `c0a7416` ; les deux jobs réussissent.

**Historique GitHub Actions : exécutions vertes et erreur volontaire**

![Historique GitHub Actions : exécutions vertes et erreur volontaire](captures/04-actions-historique.webp)

**Test échoué, déploiement ignoré**

![Test échoué, déploiement ignoré](captures/05-ci-erreur-deploy-ignore.webp)

**Pipeline rétabli après correction**

![Pipeline rétabli après correction](captures/06-ci-correction.webp)

### Questions de synthèse

1. **CI et CD :** le job `test` représente l'intégration continue (installation des dépendances et pytest). Le job `deploy` réalise le déploiement continu (construction de l'image, envoi ECR, redémarrage des conteneurs et contrôle).
2. **Pourquoi ne pas stocker des identifiants AWS du Learner Lab dans GitHub ?** Ils sont temporaires et sensibles. Le runner installé sur EC2 hérite des permissions de son rôle IAM via le profil d'instance ; aucun secret AWS permanent n'est nécessaire sur GitHub.
3. **Rôle de `/api/health` :** il vérifie que l'application redémarre et répond avec la version attendue. Sans cette étape le workflow pourrait signaler un succès alors que le service est inaccessible ou sert une ancienne version.

---

## Étape 4 — Lab 6 : Fine-tuning

Le modèle généraliste `llama3.2:3b` a été comparé au modèle LoRA spécialisé fourni par l'enseignant, `eps-assistant`. Il ne s'agit pas d'un entraînement personnel dans Colab.

### Comparaison sur une même question

**Question :** Quelle est l'adresse de l'École Polytechnique de Sousse ?

- Modèle généraliste : réponse inexacte (adresse inventée).
- Modèle affiné : adresse correcte conformément au jeu de référence du lab.

**Réponse du modèle généraliste**

![Réponse du modèle généraliste](captures/07-llama-adresse-inexacte.webp)

**Réponse du modèle affiné**

![Réponse du modèle affiné](captures/08-eps-adresse-correcte.webp)

### Évaluation quantitative (5 questions)

| Modèle | Rappel moyen | Réponses avec rappel > 80 % | Durée totale |
|---|---:|---:|---:|
| llama3.2:3b | 40,7 % | 0/5 | 127 s |
| eps-assistant | 100,0 % | 5/5 | 73 s |

Le rappel moyen augmente de **59,3 points de pourcentage** sur ces cinq questions. Ce petit jeu de test mesure le recouvrement avec les références, pas une exactitude universelle.

**Résultat de evaluer.py pour les deux modèles**

![Résultat de evaluer.py pour les deux modèles](captures/09-finetuning-evaluation.webp)

### Limite : hallucination

À la question sur l'existence d'un internat, le modèle propose des foyers et logements sans information confirmée dans le corpus. Le fine-tuning ne garantit pas l'absence d'hallucinations.

**Exemple de réponse non vérifiée sur l'internat**

![Exemple de réponse non vérifiée sur l'internat](captures/10-finetuning-hallucination.webp)

### Questions de synthèse

1. **Pourquoi des formulations différentes de celles de l'entraînement ?** Pour vérifier la généralisation et éviter de mesurer seulement la mémorisation des exemples identiques.
2. **Pourquoi le modèle affiné a-t-il une taille et une vitesse semblables ?** L'adaptateur LoRA est fusionné dans le modèle de base, dont l'architecture et le nombre de paramètres restent comparables ; le modèle est ensuite quantifié au format GGUF. La durée varie aussi avec la longueur des réponses.
3. **Où se trouvent le modèle et son choix ?** Dans ce lab, les poids sont dans le volume Ollama sur EC2, le nom du modèle dans `/opt/llm/.env`. L'image ECR contient l'application, pas les poids. Recréer la pile avec le modèle par défaut peut faire perdre les modèles ajoutés localement ; l'évaluation corrige ce problème avec S3 et les métadonnées Git.
4. **Si les frais changent :** il faudrait mettre à jour les données d'entraînement et réentraîner ou affiner le modèle. Le RAG permet à la place de mettre à jour le document de référence et de reconstruire l'index.

---

## Étape 5 — Lab 7 : RAG

Le RAG transforme les paragraphes de `app/connaissances.md` en vecteurs grâce au modèle d'embedding `bge-m3`. Pour une question, l'application recherche les passages les plus proches, conserve ceux dont la similarité atteint le seuil 0,45, puis les fournit au modèle en contexte. L'interface affiche les sources utilisées.

### Activation

Le contrôle `/api/health` indique `rag:true`, `embedding_pret:true` et **53 passages**.

**État de l'API après indexation**

![État de l'API après indexation](captures/11-rag-health-53.png)

Le modèle de base sans fine-tuning, augmenté par le RAG, retrouve l'adresse correcte de l'école et affiche les sources. Cela illustre la différence entre apprendre un fait dans les poids du modèle et retrouver le fait à la demande dans un document.

**Réponse de llama3.2:3b avec RAG, adresse et sources**

![Réponse de llama3.2:3b avec RAG, adresse et sources](captures/12-rag-adresse-sources.webp)

La recherche documentaire renvoie notamment :
- Cycle ingénieur : passage 24, score 0,718.
- Club de robotique : passage 43, score 0,634.
- Question générale sur le cloud : meilleur score 0,339, en dessous de 0,45 ; aucun de ces passages ne doit être ajouté comme source au prompt.

### Comparaison expérimentale

| Variante | Rappel moyen | Réponses > 80 % | Durée totale |
|---|---:|---:|---:|
| llama3.2:3b sans RAG | 41,8 % | 0/5 | 219 s |
| llama3.2:3b avec RAG | 83,3 % | 3/5 | 154 s |
| eps-assistant sans RAG | 100,0 % | 5/5 | 68 s |
| eps-assistant avec RAG | 100,0 % | 5/5 | 141 s |

Pour le modèle de base, le RAG apporte **41,5 points de rappel moyen** sur ce test. Le modèle affiné obtenait déjà 100 % sur ces cinq questions ; le RAG ajoute la traçabilité documentaire et l'actualisation des informations, avec un coût de traitement potentiellement supérieur.

**Comparaison avec et sans RAG pour llama3.2:3b**

![Comparaison avec et sans RAG pour llama3.2:3b](captures/13-rag-evaluation-llama.webp)

**Comparaison avec et sans RAG pour eps-assistant**

![Comparaison avec et sans RAG pour eps-assistant](captures/14-rag-evaluation-eps.png)

### Mise à jour sans réentraînement

Avant la modification du fichier, l'assistant connaît l'existence des sessions TEF mais ne fournit pas de date.

**Question TEF avant l'ajout du passage**

![Question TEF avant l'ajout du passage](captures/15-rag-tef-avant.webp)

Un paragraphe « Événements » est ajouté au fichier de connaissances. Après le commit et le redéploiement par GitHub Actions, la version `7963d81` est en service ; l'index passe à **54 passages**.

**Nouvel index après déploiement**

![Nouvel index après déploiement](captures/16-rag-health-54.png)

Le modèle fournit désormais la date et l'heure inscrites dans le document de l'exercice, le 14 novembre 2026 de 8 h à 16 h, avec la source 54. Cette date est un exemple historique du lab et non une prochaine session annoncée.

**Réponse TEF après actualisation documentaire**

![Réponse TEF après actualisation documentaire](captures/17-rag-tef-apres.webp)

### Questions de synthèse

1. **Fine-tuning et RAG :** les poids du modèle sont modifiés par le fine-tuning ; le RAG conserve les poids et ajoute des documents pertinents au prompt. Si les frais changent, modifier le corpus puis réindexer suffit avec le RAG. Le RAG permet aussi de citer les passages.
2. **Seuil 0,45 :** il filtre les passages insuffisamment pertinents. À 0, on accepte beaucoup de bruit (y compris des résultats peu pertinents) ; à 0,9, on risque d'écarter des informations utiles.
3. **Question de suivi :** « Et pour un étudiant étranger ? » peut manquer de contexte si seule cette question est utilisée pour la recherche. Une reformulation à partir de l'historique (« Combien coûte le cycle ingénieur pour un étudiant international ? ») ou une recherche tenant compte du contexte améliore le résultat.
4. **Pourquoi le modèle peut inventer sur l'internat ?** Une instruction textuelle n'est pas une garantie. Si aucune source ne dépasse le seuil, le code peut laisser le modèle répondre avec ses connaissances internes. Pour un assistant strictement documentaire, on peut renvoyer un refus explicite lorsqu'il n'y a aucune source pertinente.

---

## Évaluation 1 — Parties 1 à 5

### Partie 1 — Création du registre S3 versionné

Création de `llm-lab-modeles-297794962315` dans `us-east-1`. Le versionnage est activé ; le résultat de `get-bucket-versioning` indique `"Status": "Enabled"`.

**Bucket créé et versionnage activé**

![Bucket créé et versionnage activé](captures/18-s3-versionnage.webp)

### Partie 2 — Publication du modèle v1

Le fichier GGUF fourni par le professeur est publié dans le registre sous le chemin `eps-assistant/v1/model.gguf` (1,9 Gio). Le fichier local temporaire est supprimé après l'envoi.

**Sortie de aws s3 ls pour le modèle v1**

![Sortie de aws s3 ls pour le modèle v1](captures/19-s3-v1.png)

### Partie 3 — Métadonnées du modèle dans Git

Le fichier `deploy/modele.env` décrit la première version sans stocker ses poids dans Git :

```dotenv
MODEL_NOM=eps-assistant
MODEL_VERSION=v1
MODEL_S3=s3://llm-lab-modeles-297794962315/eps-assistant/v1/model.gguf
MODEL_SHA256=08cf3dd18ab37ae4392fb490059ac1f1e30cf8935749f8a8d4a341b1cbf86d36
```

Ce fichier comprend également le prompt système, qui définit le rôle de l'assistant et les modalités de réponse.

### Partie 4 — Script de déploiement

`deploy/deployer_modele.sh` lit les métadonnées, vérifie si le modèle existe déjà dans Ollama et, si nécessaire, le télécharge depuis S3, vérifie son empreinte SHA-256, le crée sous un nom versionné, puis modifie `/opt/llm/.env` pour préparer le redémarrage de l'application.

**Réponses demandées :**

1. **Pourquoi éviter le téléchargement si le modèle est déjà présent ?** Cela économise du temps, de la bande passante et du stockage temporaire. Le rollback réutilise immédiatement la version déjà importée dans Ollama.
2. **Si SHA-256 ne correspond pas ?** Le script s'arrête avec un code d'erreur et supprime le fichier temporaire. La bascule n'a pas lieu et le fichier `.env` n'est pas modifié par cette étape.
3. **Pourquoi `eps-assistant:v1` et pas simplement `eps-assistant` ?** Une étiquette explicite permet de distinguer et conserver plusieurs versions, de savoir laquelle tourne et de revenir à une version précise.

### Partie 5 — Intégration du script au pipeline

Le job `deploy` appelant `bash deploy/deployer_modele.sh` a réussi. Le premier déploiement v1 correspond au commit `82b8259`. La capture du job montre 46 s pour le modèle et 58 s pour le job complet.

**Exécution réussie du pipeline avec déploiement du modèle**

![Exécution réussie du pipeline avec déploiement du modèle](captures/20-pipeline-v1.webp)

Extrait du journal réel copié depuis GitHub Actions (la capture disponible ci-dessus présente les étapes repliées) :

```text
Run bash deploy/deployer_modele.sh
== Modèle demandé : eps-assistant:v1
== 1/3 Téléchargement depuis le registre : s3://llm-lab-modeles-297794962315/eps-assistant/v1/model.gguf
== 2/3 Vérification de l'empreinte SHA-256
/opt/llm/.modele-en-cours.gguf: OK
== 3/3 Création dans Ollama
...
success
== Bascule de l'application sur eps-assistant:v1
Fichier .env mis à jour : l'étape suivante du pipeline redémarre l'application
```

Vérification finale réelle :

```text
Version 82b8259, modèle eps-assistant:v1 en service
```

L'interface affiche la version et le modèle demandés, et répond avec des sources sur les parcours du Génie Informatique.

**Modèle eps-assistant:v1 en service**

![Modèle eps-assistant:v1 en service](captures/21-interface-v1.webp)

---

## Évaluation 2 — Parties 6 et 7

### Partie 6 — Publication de v2

**Voie B choisie :** utilisation du second modèle entraîné par l'enseignant, avec le nom `mon-assistant` et l'étiquette `v2`. Il s'agit bien d'un fichier différent de v1 (empreinte différente), et non d'un entraînement personnel.

| Modèle | Emplacement S3 | Taille |
|---|---|---:|
| eps-assistant:v1 | eps-assistant/v1/model.gguf | 1,9 Gio |
| mon-assistant:v2 | mon-assistant/v2/model.gguf | 1,9 Gio |

**Vérification des deux fichiers dans le registre S3**

![Vérification des deux fichiers dans le registre S3](captures/22-s3-v1-v2.png)

### Partie 7 — Déploiement, retour arrière et restauration

Les métadonnées de `deploy/modele.env` sont remplacées par celles du modèle v2 :

```dotenv
MODEL_NOM=mon-assistant
MODEL_VERSION=v2
MODEL_S3=s3://llm-lab-modeles-297794962315/mon-assistant/v2/model.gguf
MODEL_SHA256=1c66c4ac937f76944c3869f77be4f8bb3ec16ecbe4d4655494d175ea97e9bc02
```

Le commit `9837337` lance le pipeline. Le modèle est téléchargé, vérifié et créé. La première exécution du job deploy prend 1 min 10 s (étape de déploiement du modèle : 52 s).

**Première exécution réussie du job v2**

![Première exécution réussie du job v2](captures/23-pipeline-v2.webp)

Extrait du journal réel de ce premier déploiement (étapes repliées sur la capture) :

```text
Run bash deploy/deployer_modele.sh
== Modèle demandé : mon-assistant:v2
== 1/3 Téléchargement depuis le registre : s3://llm-lab-modeles-297794962315/mon-assistant/v2/model.gguf
== 2/3 Vérification de l'empreinte SHA-256
/opt/llm/.modele-en-cours.gguf: OK
== 3/3 Création dans Ollama
...
success
== Bascule de l'application sur mon-assistant:v2
Fichier .env mis à jour : l'étape suivante du pipeline redémarre l'application
```

```text
Version 9837337, modèle mon-assistant:v2 en service
```

**Interface avec mon-assistant:v2, modèle prêt**

![Interface avec mon-assistant:v2, modèle prêt](captures/24-interface-v2-avant.webp)

#### Retour arrière vers v1

La réexécution du commit `82b8259` repasse le modèle de service sur `eps-assistant:v1`. L'ancien modèle est déjà présent dans Ollama : aucun téléchargement n'est nécessaire.

Extrait du journal réel du rollback :

```text
Run bash deploy/deployer_modele.sh
== Modèle demandé : eps-assistant:v1
Déjà présent dans Ollama : rien à télécharger
== Bascule de l'application sur eps-assistant:v1
Fichier .env mis à jour : l'étape suivante du pipeline redémarre l'application
```

**Rollback réussi en 37 s, job deploy 13 s**

![Rollback réussi en 37 s, job deploy 13 s](captures/25-rollback-v1.webp)

**Interface revenue à eps-assistant:v1**

![Interface revenue à eps-assistant:v1](captures/26-interface-rollback-v1.webp)

#### Restauration de v2

La réexécution de `9837337` restaure v2. La capture montre le journal déplié : le modèle est déjà présent, le job deploy prend 12 s, et le contrôle final confirme v2.

**Retour à mon-assistant:v2, sans nouveau téléchargement**

![Retour à mon-assistant:v2, sans nouveau téléchargement](captures/27-retour-v2.webp)

| Opération | Modèle | Durée du job deploy |
|---|---|---:|
| Premier déploiement v1 | eps-assistant:v1 | 58 s |
| Premier déploiement v2 | mon-assistant:v2 | 70 s |
| Retour à v1 | eps-assistant:v1 | 13 s |
| Restauration de v2 | mon-assistant:v2 | 12 s |

---

## Évaluation 3 — Parties 8 et 9

### Partie 8 — Personnalisation de l'interface

Les modifications sont dans `app/static/index.html`. Les identifiants nécessaires au JavaScript ont été conservés.

- Couleur principale vert canard (`#0f766e`), fond sombre et accents turquoise.
- Bandeau EPS, titre « Assistant de Oumayma » et sous-titre « Polytechnique Sousse · Assistant intelligent ».
- Bulles de discussion arrondies, message d'accueil et champ de code d'accès.
- Personnalisation supplémentaire : raccourcis thématiques (Formations, Frais de scolarité, Admissions, Campus et contact), bouton « Nouvelle conversation » et pied de page signé.

**Avant :**

**Interface avant personnalisation**

![Interface avant personnalisation](captures/24-interface-v2-avant.webp)

**Test volontairement cassé (partie 8.5) :** après avoir remplacé le titre `LLM Lab` par `Assistant de Oumayma`, le test `test_page_accueil` échoue car il cherche encore l'ancien texte.

**Journal pytest : AssertionError sur test_page_accueil**

![Journal pytest : AssertionError sur test_page_accueil](captures/28-test-accueil-echec.png)

**Correction :** mise à jour du test dans `tests/test_api.py` pour vérifier `"Assistant de" in r.text`. Le pipeline du commit `4c10072` repasse au vert.

**CI/CD réussi après mise à jour du test**

![CI/CD réussi après mise à jour du test](captures/29-test-accueil-correction.webp)

**Après :** interface personnalisée, commit `38dae46`, modèle v2 prêt.

**Interface personnalisée avec accueil, raccourcis et nouvelle conversation**

![Interface personnalisée avec accueil, raccourcis et nouvelle conversation](captures/30-interface-personnalisee.webp)

### Partie 9 — Questions de synthèse

**1. Pourquoi le fichier du modèle n'est-il pas dans Git ? Qu'est-ce qui y est à la place ?**

Le modèle GGUF pèse environ 2 Go : le stocker dans Git alourdirait les clones et l'historique et dépasserait les limites usuelles de fichiers. Les poids sont conservés dans S3. Git contient un fichier `deploy/modele.env` avec le nom, la version, l'URI S3, l'empreinte SHA-256 et le prompt système.

**2. À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans modifier le fichier de métadonnées ?**

Elle vérifie l'intégrité des octets téléchargés et leur correspondance avec le modèle désigné par le commit. Si un fichier différent est téléchargé, le contrôle échoue et le script annule le déploiement avant de modifier le fichier `.env`. Nuance : si le modèle versionné existe déjà dans Ollama, le script actuel saute le téléchargement et ne vérifie pas de nouveau S3 ; il réutilise le modèle déjà installé.

**3. Pourquoi une URL d'envoi pré-signée au lieu d'identifiants AWS dans Colab ?**

L'étape 10 du notebook (consultée sans exécution car voie B) génère une URL S3 signée pour une opération `PutObject` sur une clé précise, avec une expiration demandée d'une heure (ou plus tôt si les identifiants temporaires expirent). Colab peut envoyer le fichier sans recevoir les clés AWS. Cela limite les droits, la durée et la portée de l'accès. L'URL reste sensible jusqu'à son expiration et ne doit pas être publiée.

**4. Pourquoi activer le versionnage S3 si le chemin contient déjà v1/v2 ?**

Les chemins nomment les versions fonctionnelles du modèle. Le versionnage S3 conserve les révisions d'un même objet lorsqu'il est écrasé ou supprimé, ce qui permet de récupérer une ancienne révision même au sein d'un chemin `v1` ou `v2`. Les deux mécanismes sont complémentaires.

**5. Pourquoi le retour vers v1 est très rapide ? Que prévoir pour 20 versions successives ?**

Le modèle v1 était déjà dans Ollama ; le pipeline n'avait donc ni à le télécharger ni à le recréer. Il devait seulement changer la configuration et redémarrer le service. Pour 20 versions, il faut une politique de rétention, surveiller l'espace disque, supprimer prudemment les modèles locaux inutilisés, conserver les versions de référence dans le registre S3 et vérifier qu'un rollback reste possible. Il faut également gérer le cycle de vie des anciennes révisions S3.

---

## Bonus et bilan

### Bonus A — Bascule directe entre modèles

La comparaison a été effectuée avec la même version applicative `c7f0baa`. Les réponses sont identifiées par le nom du modèle réellement utilisé.

**v1 :** réponse avec `eps-assistant:v1`.

**Réponse signée eps-assistant:v1**

![Réponse signée eps-assistant:v1](captures/31-bonus-a-v1.webp)

**v2 :** réponse avec `mon-assistant:v2`.

**Réponse signée mon-assistant:v2**

![Réponse signée mon-assistant:v2](captures/32-bonus-a-v2.webp)

**Comparaison dans un même fil :** l'application garde la même version `c7f0baa` mais l'étiquette du modèle change. La réponse v2 cite les cinq parcours (59,3 s). La réponse v1 suivante parle du tronc commun et du choix de spécialité (101,7 s), sans énumérer les cinq parcours ; ce résultat illustre que les modèles peuvent répondre différemment. Il ne suffit pas à conclure à une supériorité générale de v2.

**Deux réponses signées par des modèles différents dans le même fil**

![Deux réponses signées par des modèles différents dans le même fil](captures/33-bonus-a-comparaison.webp)

**Questions :**
- Après le dernier commit de déploiement, le modèle attendu est celui décrit dans `deploy/modele.env`, ici `mon-assistant:v2`. Un changement direct à chaud est temporaire par rapport à l'état déclaré dans Git : le pipeline suivant applique le modèle déclaré. Après la bascule manuelle finale vers v2, le contrôle ci-dessous a confirmé le modèle prêt ; l'index indiquait encore 0 passages à cet instant. Le test d'un nouveau commit après la bascule reste à confirmer (session Learner Lab interrompue).
- Un déploiement par commit est préférable en production pour la traçabilité, la reproductibilité, la validation CI/CD, l'audit et la possibilité de retour arrière.

**Dernier contrôle API : v2 prête, index à 0 au moment de la vérification**

![Dernier contrôle API : v2 prête, index à 0 au moment de la vérification](captures/34-bonus-a-health.png)

### Bonus B — Fine-tuning personnel dans Colab

Non demandé / non réalisé : j'ai suivi la voie B de l'évaluation 2, avec le modèle du professeur. Je ne revendique donc pas le bonus B.

### Conclusion

Le projet met en œuvre la reconstruction automatisée de l'infrastructure, l'intégration et le déploiement continus, la spécialisation de l'assistant, le RAG, le stockage versionné des modèles et la personnalisation de l'interface. Les captures et extraits réels montrent le déploiement v1/v2, le rollback et le retour à v2.

**À noter :** les journaux du premier déploiement v1/v2 et du rollback v1 sont reproduits sous forme d'extraits textuels authentiques, accompagnés des captures des jobs correspondants ; les captures ne montrent pas toutes les étapes dépliées. Les contrôles correspondent aux dates des captures, pas à une garantie de disponibilité permanente de l'instance Learner Lab. Un commit de rendu déclenchera également le pipeline ; il faudra vérifier son résultat si l'instance est disponible.
