---
license: © 2026 Tom Avenel under 󰵫  BY-SA 4.0
title: TP Exécuter des tests d'intégration avec des services conteneurisés et publier des rapports JUnit
type: cours
sidebar:
  order: 10
---

## Contexte professionnel

Par ailleurs, GitLab sait interpréter les rapports de test au format **JUnit XML**, ce qui permet de visualiser directement dans l'interface :

* le nombre de tests exécutés ;
* les succès ;
* les échecs ;
* les erreurs ;
* l'historique des résultats.

Dans cet exercice, vous allez configurer un pipeline capable d'exécuter des tests Python puis publier les résultats dans GitLab sous forme de rapport JUnit.

## Objectifs pédagogiques

À l'issue de cet exercice, vous serez capable de :

* Générer un rapport JUnit avec Pytest.
* Publier un rapport de test dans GitLab.
* Diagnostiquer un test en échec.
* Exploiter les fonctionnalités de reporting intégrées à GitLab.

## Compétences visées

* GitLab CI/CD
* Tests automatisés
* Qualité logicielle
* Observabilité des pipelines

## Contexte de l'exercice

Votre équipe développe une application Python qui s'appuie sur une batterie de tests unitaires.

Avant chaque intégration de code, les tests doivent être exécutés automatiquement afin de détecter les régressions le plus tôt possible.

Le responsable qualité souhaite également disposer d'un tableau de bord permettant de visualiser rapidement :

* les tests exécutés ;
* les éventuels échecs ;
* les tendances de qualité du projet.

Votre mission consiste à mettre en place cette chaîne de validation dans GitLab CI/CD.

## Partie 1 – Créer un premier test automatisé

### Objectif

Mettre en place un test simple afin de valider le fonctionnement de Pytest dans le pipeline.

### Étapes

Créez le fichier `tests/test_sample.py` :

```python
# tests/test_sample.py
def test_ok():
    assert 1 + 1 == 2
```

Ce test vérifie simplement qu'une opération arithmétique élémentaire retourne le résultat attendu.

Même si cet exemple est volontairement minimaliste, il reproduit le principe utilisé dans les applications réelles :

* préparation des données ;
* exécution d'une fonctionnalité ;
* vérification du résultat attendu.

Lancez le test avec le mini pipeline suivant :

```yaml
unit-tests:
  stage: test
  image: python:3.12-alpine

  before_script:
    - pip install pytest-cov
  script:
    - pytest --junitxml=report.xml
```

## Partie 2 – Publier le rapport de tests

### Objectif

Permettre à GitLab d'analyser automatiquement les résultats des tests.

La section :

```yaml
artifacts:
  when: always
  reports:
    junit: report.xml
```

indique à GitLab :

* où se trouve le rapport ;
* qu'il doit être interprété comme un rapport JUnit ;
* qu'il doit être conservé même en cas d'échec.

### Pourquoi utiliser JUnit ?

JUnit est devenu le standard de facto pour les rapports de tests automatisés.

GitLab peut alors :

* compter les tests ;
* afficher les erreurs ;
* comparer plusieurs pipelines ;
* intégrer les résultats dans les Merge Requests.

### Génération du rapport JUnit

Pytest produit un rapport XML compatible avec le standard JUnit avec la ligne de commande :

```sh
pytest --junitxml=report.xml
```

:::tip

La plupart des frameworks de tests supportent la création d'un rapport de tests au format de JUnit. Quelques exemples :

**Jest**

```sh
npx jest --ci --reporters=default --reporters=jest-junit
```

**PHPUnit**

```sh
phpunit --log-junit report.xml
```

ou avec les versions récentes :

```sh
phpunit --junit report.xml
```

**Maven Surefire (JUnit / TestNG)**

```sh
mvn test
```

Les rapports JUnit sont alors générés automatiquement dans :

```text
target/surefire-reports/
```

**Gradle**

```sh
./gradlew test
```

Les rapports XML sont générés dans :

```text
build/test-results/test/
```

**Go (avec go-junit-report)**

```sh
go test -v ./... | go-junit-report > report.xml
```

**.NET**

```sh
dotnet test --logger "junit;LogFilePath=report.xml"
```

:::

### Résultat attendu

GitLab génère automatiquement un rapport contenant :

* nombre de tests exécutés ;
* nombre de succès ;
* nombre d'échecs ;
* temps d'exécution.

Ce rapport est accessible :

* Dans l'exécution du pipeline, onglet **Tests**
* Dans le résumé d'une Merge-Request associée

![GitLab.com — test report](@assets/gitlab/test-report.png)

## Partie 3 – Simuler un échec de test

### Objectif

Comprendre le fonctionnement des rapports JUnit en cas d'erreur.

### Étapes

Modifiez le test :

```python
def test_ok():
    assert 1 + 1 == 3
```

Effectuez un nouveau commit puis relancez le pipeline.

### Résultat attendu

1. Le job échoue.
2. GitLab affiche :
   * le détail de l'échec ;
   * la pile d'exécution ;
   * le test concerné ;
   * le rapport JUnit associé.

L'échec doit être visible :

* dans les logs ;
* dans le rapport de test ;
* dans les widgets GitLab liés aux tests.

Cette capacité d'analyse accélère considérablement les investigations lors des régressions.

## Partie 4 - Mesurer et exploiter la couverture de code (Code Coverage)

Le code coverage permet de répondre à la question :

> Quelle proportion du code est réellement exécutée par les tests ?

Dans un contexte industriel, cet indicateur est utilisé pour évaluer la qualité du jeu de tests mais surtout pour détecter les zones de code non testées et pour imposer des seuils minimaux de qualité.

GitLab CI/CD permet d’extraire et d’afficher automatiquement ce pourcentage dans l’interface pipeline via l’option `coverage:` contenant une expression régulière (RegExp) capable d'extraire l'information des résultats d'exécution des tests.

### Mise en place du job CI

La commande `pytest --cov=app` indique à `pytest` d'instrumenter le code du module `app/` et de mesurer les lignes exécutées pendant les tests.

:::tip

L'option `--cov-report=term-missing` permet d'afficher dans le terminal (i.e.rdans les logs du Job) les informations sur les lignes de code non couvertes par les tests.

:::

Ajoutez ou adaptez le job suivant :

```yaml
unit-tests:
  stage: test
  image: python:3.12-alpine

  before_script:
    - pip install pytest-cov

  script:
    - pytest -v --junitxml=report.xml --cov=app --cov-report=term-missing

  coverage: '/TOTAL\s+\d+\s+\d+\s+(\d+%)/'

  artifacts:
    when: always
    reports:
      junit: report.xml
    paths:
      - report.xml
```

:::link

Le coverage est généralement un paramètre à ajouter au framework de test utilisé. Il est également nécessaire de fournir la RegExp permettant de parser la sortie du coverage.

Des exemples sont fournis dans la documentation pour un ensemble de frameworks : <https://docs.gitlab.com/ci/testing/code_coverage/coverage_reporting/?tab=Python+and+Ruby#coverage-regex-patterns>.

:::

### Visualisation dans GitLab

Une fois configuré, GitLab affiche :

* le pourcentage de coverage dans la MR ;
* une tendance de couverture dans le temps (si activée) ;
* une indication visuelle dans le pipeline.

## Bonnes pratiques professionnelles

* **Toujours publier les rapports** : Utiliser `when: always` afin de conserver les résultats même lorsque le job échoue. Sans cela, le rapport pourrait être perdu précisément lorsqu'il est nécessaire.
* **Automatiser les validations**. Les tests doivent être exécutés (si les ressources le permettent) :
  * à chaque commit ;
  * à chaque Merge Request ;
  * avant chaque déploiement.
* Cette approche s'inscrit dans une stratégie **Shift Left** visant à détecter les défauts le plus tôt possible.
* Certains éléments ne doivent pas être testés, et la couverture de tests doit exclure :
  * le code généré ;
  * les configurations ;
  * les scripts d’infrastructure.
* Dans les projets avancés, un seuil minimal peut être imposé et les merge requests peuvent être bloquées si la couverture baisse (pratique dite de _quality gate_).

:::caution

**Ne pas viser 100% de couverture aveuglément !** Une couverture élevée ne garantit pas la qualité des tests. L’objectif est :

* la pertinence des tests ;
* la couverture des cas critiques ;
* la réduction du risque métier.

:::

## Questions de validation

1. Pourquoi utiliser `when: always` pour les rapports ?
2. Où GitLab affiche-t-il les résultats des tests ?

:::correction

1. Utiliser `when: always` garantit que le rapport de test est conservé même si le job échoue. Sans cette option et si le pipeline échoue, le rapport peut ne pas être disponible, rendant l'analyse plus difficile. Cette pratique est fortement recommandée en environnement professionnel.
2. GitLab exploite automatiquement les rapports JUnit et les affiche :
   * dans les détails du pipeline ;
   * dans la vue du job ;
   * dans certaines Merge Requests ;
   * dans les widgets de qualité associés au projet.
Cela permet d'identifier rapidement les régressions sans parcourir manuellement les logs.

:::
