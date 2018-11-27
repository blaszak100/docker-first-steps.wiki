1. Create regular Spring Boot app with controller. 
2. Extends the main class by SpringBootServletInitializer  


```java
@SpringBootApplication  
public class Application extends SpringBootServletInitializer {

    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
        return application.sources(Application.class);
    }

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
 }
```  
3. Maven basic setup 

```xml
<parent>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-starter-parent</artifactId>
 <version>2.0.5.RELEASE</version>
 <relativePath/>
</parent>
<properties>
 <java.version>1.8</java.version>
 <start-class>package.main.class.name</start-class>
</properties>

<dependencies>
 <dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
 </dependency>
 <dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-tomcat</artifactId>
  <scope>provided</scope>
 </dependency>
 <--!...-->
</dependencies>

<packaging>war</packaging>

```

4. `mvn clean package`
5. deploy war to tomcat:8.5 (It is with jdk 1.8):  
`docker run -it --rm -p 8888:8080 -v /path/to/your/app.war:/usr/local/tomcat/webapps/app.war  --name tomcat1  tomcat:8.5`
6. Check if is it working by typing in your browser 
localhost:8888/app/
7. To run your app as main -> just by typing ip address:port/ you have to overwrite ROOT.war  
```
docker run -it --rm -p 8888:8080 
-v /your/App.war:/usr/local/tomcat/webapps/ROOT.war 
-v /your/App:/usr/local/tomcat/webapps/ROOT  
--name tomcat1  tomcat:8.5
```
8. you can create docker-compose.yml
```
version: '1'
services:
  web:
    image: tomcat:version 
    ports:
    - "8080:8080"
    volumes:
    - ./target/App.war:/usr/local/tomcat/webapps/ROOT.war
    - ./target/App:/usr/local/tomcat/webapps/ROOT
```

and run your App from maven project Directory where you store docker-compose.yml and type:  
`docker-compose up`  
or if you want build into docker type:  
`docker run --rm -it -v $(pwd):/project -w /project maven mvn package && docker-compose up`

