## Automated testing (Josh)
* We know that you want your website to provide a safe and reliable experience to your users both internal and external.
* Automated testing drastically reduces the occurrence of bugs and the cost of maintenance over the life of a system.
* Our CI/CD pipeline performs continuous testing:  
        COMMIT -> BUILD -> ***TEST*** -> QUALITY CHECK -> DEPLOY
* Testing tool: Jenkins -> Maven -> JUnit:  
        - Unit testing  
        - Integration testing on embedded DBs and REST microservices
* Quality tools:  
        - JaCoCo: test coverage reports - we are aiming for 80% coverage  
        - SonarQube: analyzes code to report non-conformance to best practices
* In my experience, automated testing stops nasty problems before they have a chance to be hidden or propagate - an absolute must for a web-based system.

## Back to Kevin