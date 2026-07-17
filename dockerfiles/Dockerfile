# syntax=docker/dockerfile:1

##
# Multi-stage Dockerfile for a Spring Boot (Maven) application.
# - Stage "build": compiles the application and produces a runnable jar
# - Stage "run": runs the jar on a lightweight JRE image
#
# Note about the jar copy:
# Spring Boot may generate an additional *-original.jar. We copy the main jar
# by matching "*-SNAPSHOT.jar" to avoid copying the original one.
##

FROM eclipse-temurin:21-jdk-alpine AS build

WORKDIR /app

COPY pom.xml .
COPY mvnw .
COPY .mvn .mvn

RUN chmod +x mvnw

# Copy application sources last for better Docker layer caching
COPY src ./src

RUN ./mvnw -q -DskipTests package


FROM eclipse-temurin:21-jre-alpine-3.22

WORKDIR /app

RUN apk update && apk upgrade

COPY --from=build /app/target/*-SNAPSHOT.jar app.jar

EXPOSE 8084

ENTRYPOINT ["java","-jar","/app/app.jar"]

