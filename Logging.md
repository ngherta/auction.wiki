# Logback

LOT project uses the integrated Logback logging framework from Spring boot, and the SLF4J implementation (Simple Logging Facade for Java).

## Logging configuration

The main configuration for Logback is found in the: `Backend/src/main/resources/logback/logback-spring.xml` file.

## Filters

LOT has 2 custom filters:

1. **RequestResponseLoggingFilter** - logs each request and each response of all controllers
2. **TransactionLoggingFilter** - logs when the transaction began, and when it finished

## Annotations

Only one logging related annotation was used in LOT: `@SLF4J`.
This annotation exposes a private static final log variable, so that we don't have to create it for every class we want to log.

## Log level 

There are 6 levels of logging: `TRACE, DEBUG, INFO, WARN, ERROR, OFF`
It is possible to use different log level by changing it in `application.properties` or using Spring Boot Admin.
