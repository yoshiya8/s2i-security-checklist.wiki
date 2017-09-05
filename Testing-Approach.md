## Automated testing (Josh)
* We don't want our website to make the news... except as an example of a stunning success!
* Automated testing drastically reduces the occurrence of bugs and the cost of maintenance over the life of a system.
* Our CI/CD pipeline performs continuous testing:  
        COMMIT -> BUILD -> ***TEST*** -> QUALITY CHECK -> DEPLOY
* Testing tool: Jenkins -> Maven -> JUnit:  
        - Unit testing  
        - Integration testing on embedded DBs and REST microservices
* Quality tools:  
        - Cobetura: test coverage reports - we are aiming for 80% coverage  
        - SonarQube: analyzes code to report non-conformance to best practices
* In my experience, automated testing stops nasty problems before they have a chance to be hidden or propagate - an absolute must for a web-based system.