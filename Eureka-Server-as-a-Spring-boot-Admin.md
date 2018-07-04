Follow below steps to make Eureka server as a spring boot admin
   
1. Add **@EnableAdminServer** annotation in Application class.

2. Add below variable for spring boot admin in application.yml

   * spring:
*      boot:
*        admin:
*           context-path: /admin

3. Add below dependencies in bootstrap.yml

   spring:
     application:
       name: Eureka-Server
     cloud:
       config:
           uri: ${CONFIG_SERVER_URL:http://localhost:8888}

   4 . Add below dependencies in pom.xml

             <!-- Spring boot admin start -->
              <dependency>
                     <groupId>de.codecentric</groupId>
                     <artifactId>spring-boot-admin-server</artifactId>
                     <version>1.5.7</version>
              </dependency>
              <dependency>
                     <groupId>de.codecentric</groupId>
                     <artifactId>spring-boot-admin-server-ui</artifactId>
                     <version>1.5.7</version>
              </dependency>
              
              <dependency>
                     <groupId>org.springframework.boot</groupId>
                     <artifactId>spring-boot-starter-web</artifactId>
              </dependency>
              <!-- Spring boot admin end -->
              <dependency>
                     <groupId>org.springframework.boot</groupId>
                     <artifactId>spring-boot-starter-test</artifactId>
                     <scope>test</scope>
              </dependency>
