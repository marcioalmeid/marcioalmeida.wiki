*  cf login -a api.run.pivotal.io (login)
*  cf scale cf-spring -i 2 (Scale instances)
*  cf scale cf-spring -m 1G (Scale memory)
*  cf scale cf-spring -k 516M (Scale disk)
*  cf logs cf-spring  (logs)

**(create database service )**
*  cf marketplace -s elephantsql
*  cf create-service elephantsql turtle cf-spring-db 
*  cf bind-service cf-spring cf-spring-db 
*  cf restart cf-spring (restart app)