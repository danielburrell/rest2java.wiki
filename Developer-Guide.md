This document serves as a brief guide to developers or maintainers looking to work with this library.

##Recommended Tooling
- Github (Development)
- Git Shell (Deployment)
- Eclipse (Development)
- Kleopatra (Deployment)
- gpg (Deployment)

##Checkout
In eclipse 
- File -> New -> Checkout Maven Projects From SCM
- Select the git connector
- https://github.com/danielburrell/rest2java.git

##Build
- Rightclick the project -> Maven Clean
- Rightclick the project -> Maven Install

##Deploy
- Open Git Shell
- cd rest2java root directory
- mvn clean deploy
- mvn release:clean release:prepare
- mvn release:perform
- enter password for keyring access to sign each of the 4 artifacts
