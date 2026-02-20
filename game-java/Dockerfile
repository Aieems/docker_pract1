FROM eclipse-temurin:17-jdk-alpine

LABEL version "1.0.1"

WORKDIR /testdir/java

COPY . .

RUN javac game.java

CMD [ "java", "game" ]

 