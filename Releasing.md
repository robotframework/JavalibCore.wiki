This document has instructions for the developers who are making a new release of JavalibCore

0. Remember to do git pull, mvn clean package, and mvn integration-test 
1. Update version number in pom.xml <version>1.0.1</version>
2. git commit -m "Version 1.0.1" pom.xml
3. git tag 1.0.1
4. mvn clean verify
5. git push
6. git push --tags
7. Update to sonatype (TODO: how the hell to do that?)
   - mvn deploy
   - Go to https://oss.sonatype.org/index.html#welcome, log in with Sonatype creadentials, find the staging repository and do close & release
8. Update version number in pom.xml to <version>1.0.2-SNAPSHOT</version>
9. git commit -m "Version SNAPSHOT" pom.xml; git push
10. Upload the package target/javalib-core-1.0.1.jar to github download page
11. Update [[Release Notes]]
13. send release email & celebrate