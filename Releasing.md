This document has instructions for the developers who are making a new release of JavalibCore

0. Remember to do git pull, mvn clean package, and mvn integration-test 
1. Update version number in pom.xml <version>1.0</version>
2. git commit -m "Version 1.0" pom.xml
3. git tag 1.0
4. mvn clean package
5. git push --tags
6. Update version number in pom.xml to <version>1.1-SNAPSHOT</version>
7. git commit -m "Version SNAPSHOT" pom.xml; git push
8. Upload the package target/javalib-core-1.0.jar to github download page
9. Update [[Release Notes]]
10. Update to sonatype (TODO: how the hell to do that?)
11. send release email & celebrate