FROM eclipse-temurin:17-jdk-alpine

LABEL version "1.0.1"

WORKDIR /testdir/java 

COPY . .

RUN javac calc.java

CMD ["java", "calc"]
