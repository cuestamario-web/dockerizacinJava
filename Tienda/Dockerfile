FROM eclipse-temurin:17

WORKDIR /app

COPY src ./src

WORKDIR /app/src

RUN javac store/*.java

CMD ["java", "store.Main"]