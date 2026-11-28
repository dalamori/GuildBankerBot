## BUilder
FROM gradle:jdk21-noble AS build
WORKDIR /app
COPY . .
RUN ["gradle", "bootJar", "--no-daemon"]

## Runner
FROM eclipse-temurin:21-jre-jammy
WORKDIR /app
# COPY deploy/application.properties application.properties
COPY --from=build /app/build/libs/*.jar app.jar
CMD ["java", "-jar", "app.jar"]
