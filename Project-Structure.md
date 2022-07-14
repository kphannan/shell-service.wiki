
# Overview

Project layout is based on convention established by the Gradle build tool.  A multi-project build is the foundation for this layout, which provides for a an optional library in the `lib` directory and the primary deliverable application in the `app` directory.  Refer to the [Gradle documentation][gradle-multiproject] for more detail.


![Project root folder](assets/folders/root.png)

Only the top 2 directory levels are shown here.  Subsequent sections will address the lower levels.

    Project Root
    ├── app
    |   ├── src
    |   |   └── .......
    |   └── build.gradle
    ├── config
    |   ├── checkstyle
    |   |   └── checkstyle.xml
    |   └── pmd
    |       └── pmd.xml
    ├── lib
    |   ├── src
    |   |   └── .......
    |   └── build.gradle
    ├── .gitignore
    ├── settings.gradle
    └── lombok.config

### QA Tools

- [Coding standards (checkstyle)][checkstyle]
- [Static code analyzer (PMD)][pmd]


## Source (App or Library)

Java projects include `src` and `test` directories as standard.  No need to elaborate on these.

Behavior Driven Development (BDD) and REST functional tests are located in the `bdd` and `functional` directories respectively.  These tests are specified in [Gherkin style][gherkin] `.feature` files.


![source folder](assets/folders/code.png)

    <project root>
    └── src
        ├── functional
        |   ├── features
        |   |   └── (package)
        |   ├── java
        |   |   └── (package)
        |   └── resources
        |       └── karate-config.js
        ├── main
        |   ├── java
        |   |   └── (package)
        |   └── resources
        |       └── application.yml
        ├── test
        |   ├── java
        |   |   └── (package)
        |   └── resources
        |       └── application.yml
        └── bdd
            ├── features
            |   └── (package)
            ├── java
            |   └── (package)
            └── resources
                └── .....

## Application

An *application* is essentially a spring boot REST service structured in *Controller*, *Service* and *Persistence* layers, each in separate directories.  Overall configuration classes exist in the `config` directory.  Use of a convention like this will allow developers to more readily navigate services.

![Application source folder](assets/folders/main.png)

Within the resources directory there is an optional `db` directory which will contain [Liquibase changesets][liquibase] changesets.

    src
    └── main
        ├── java
        |   └── (package)
        |       ├── config
        |       |   ├── model.java
        |       |   └── PartnerService.java
        |       ├── controller
        |       |   ├── model
        |       |   |   ├── Request.java
        |       |   |   └── Response.java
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
            |   |       └── 000000001-Create-Entity.yaml
            |   └── db.changelog-master.yml
            └── application.yml

- **config**
  - Overall configuration classes / properties
  - Definitions of partner service attributes
- **controller**
  - May contain one or more controller implementation classes
  - **model**
    - Implementation of API request/response classes (Swagger)
- **model**
  - Domain Object Model of this service
- **persistence**
  - **model**
    - Persistent (`@Entity`) objects
  - **repository**
    - JPA repository interfaces and implementation
- **service**
  - service business logic implementation

## Unit tests

![Unit test folder](assets/folders/test.png)

Files in the test directory tree will mostly duplicate those from the `src` directory, only the filenames will include **Test**

    src
    └── test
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

## Behavioral Driven Development (BDD)

One or more tools may be used to provide for BDD test suites.  Each tool has its use and is up to the authors of the component as to which one(s) to use.

### Karate BDD for functional tests

A basic set of tests are implemented using [Karate BDD][karatebdd].  These tests serve as examples of how to verify ***health*** endpoints needed for integration with Kubernets / OpenShift orchestration platforms.  These endpoints are implemented using `Actuator` based health groups.

![Karate BDD test folder](assets/folders/bdd-karate.png)

    src
    └── functional
        ├── features
        |   └── (package) (com.example.somefeature)
        |       ├── Endpoint.feature
        |       └── Health.feature
        ├── java
        |   └── (package) (com.example.somefeature)
        |       └── KarateRunnerBDD.java
        └── resources
            └── karate-config.js

Key files
| file                              | Use |
| --------------------------------- | --- |
| [karate-config.js][karate-config] | Environment specific configuration |
| [KarateRunnerBDD.java][karate-runner]              | Main test runner |
| [*.feature][karate-script]        | Indidual feature test suite |

`KarateRunnerBDD.java` will execute all the feature files located in the same or descendent folders.  Keep this in mind when organizing feature files.  Feature tests should be organized in a meaningful fashion.  Placing all tests in a single feature file, or all feature files in a single directory should be avoided.

### Cucumber for component BDD tests

Add basic content for [Cucumber][cucumber], [RestAssured][restassured] and [Selenium][selenium].

### Serenity

Insert a brief description of [Serenity][serenity] based testing.

---

[checkstyle]: https://checkstyle.sourceforge.io "Checkstyle website"

[gherkin]: https://cucumber.io/docs/gherkin/reference/ "Cucumber style Gherkin"

[gradle-multiproject]: https://docs.gradle.org/current/userguide/multi_project_builds.html "Gradle Multi-project documentation"

[karatebdd]: https://github.com/karatelabs/karate "Karate website"
[karate-config]: https://github.com/karatelabs/karate#configuration "Runtime configuration"
[karate-wiki]: https://github.com/karatelabs/karate/wiki "Karate wiki"
[karate-runner]: https://github.com/karatelabs/karate#junit-5 "Karate JUnit 5 Runner"
[karate-script]: https://github.com/karatelabs/karate#script-structure "Karate feature file syntax"

[liquibase]: https://www.liquibase.com "Liquibase website"

[pitest]: http://pitest.org "PiTest website"

[pmd]: https://pmd.github.io "PMD website"

[serenity]: https://serenity-bdd.info "Serenity website"

[cucumber]: https://cucumber.io/ "Cucumber website"

[restassured]: https://rest-assured.io "Rest Assured website"

[selenium]: https://www.selenium.dev "Selenium website"


