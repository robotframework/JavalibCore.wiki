This document has instructions for the developers who are making a new release of JavalibCore

0. Remember to do git pull, mvn clean package, and mvn integration-test 
1. Update version number in pom.xml <version>1.0</version>
2. git tag 1.0
3. mvn clean package
4. git push --tags
5. Upload the package target/javalib-core-1.0.jar to github download page
6. Update [[Release Notes]]
7. Update to sonatype (TODO: how the hell to do that?)
8. send release email & celebrate