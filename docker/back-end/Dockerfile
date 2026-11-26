# For upload to docker hub
FROM eclipse-temurin:17-jre-jammy
ADD back-end/target/ring-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]