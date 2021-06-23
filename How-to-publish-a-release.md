How to publish a release:
1. Bump gradle version to release and push to master
1. Tag commit with release number
1. Create github release
1. On local machine run ./gradlew publish
1. This should sign and publish to nexus staging area
1. To release the staged artifact, follow this guide: https://kotlinfrompython.com/2018/01/18/how-to-publish-artifacts-to-maven-central-via-gradle/#step5