
# Overview

![Project root folder](assets/folders/root.png)

Only the top 2 directory levels are shown here.  Subsequent diagrams will address the lower levels.

    Project Root
    ├── app
    |   ├── src
    |   |   └── .......
    |   └── build.gradle
    ├── lib
    |   ├── src
    |   |   └── .......
    |   └── build.gradle
    ├── .gitignore
    ├── settings.gradle
    └── lombok.config

## Source (App or Library)

![source folder](assets/folders/main.png)

This is a detailed view of the source directory.  A test directory is very similar, only it has fewer resources.

    src
    └── main
        ├── java
        |   └── (package)
        |       ├── config
        |       |   ├── model.java
        |       |   └── PartnerService.java
        |       ├── controller
        |       |   └── Controller.java
        |       ├── persistence
        |       |   ├── model
        |       |   |   └── Entity.java
        |       |   └── repository
        |       |       └── Repository.java
        |       └── service
        |           └── Service.java
        └── resources
            ├── db
            |   ├── changelog
            |   |   └── 000000001-InitialLoad
            |   |       ├── db.changelog-master.yml
            |   |       └── 000000001-Create-AppThrottle.yaml
            |   └── db.changelog-master.yml
            └── application.yml

## Application

![Application source folder](assets/folders/main.png)
## Unit tests

![Unit test folder](assets/folders/test.png)

Files in the test directory tree will mostly duplicate those from the `src` directory, only the filenames will include **Test**

    src
    └── main
        ├── java
        |   └── (package)
        |       ├── config
        |       |   ├── modelTest.java
        |       |   └── PartnerServiceTest.java
        |       ├── controller
        |       |   └── ControllerTest.java
        |       ├── persistence
        |       |   ├── model
        |       |   |   └── EntityTest.java
        |       |   └── repository
        |       |       └── RepositoryTest.java
        |       └── service
        |           └── Service.java
        └── resources
            └── application.yml

## Function Tests (BDD)

![Karate BDD test folder](assets/folders/bdd-karate.png)
    src
    └── bdd
        ├── features
        |   └── package (com.discover.loan.origination.throttle)
        |       ├── Eligible.feature
        |       └── Health.feature
        ├── java
        |   └── package (com.discover.loan.origination.throttle)
        |       ├── KarateRunnerBDD.java
        └── resources
            └── karate-config.js
