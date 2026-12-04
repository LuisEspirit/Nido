# Imagen para desplegar Nido en Render (o cualquier nube con Docker).
# El frontend Angular ya esta compilado dentro de src/main/resources/static,
# asi que un solo jar sirve la API (/api/v1) y la aplicacion web (/).

# 1) Compilar el jar con Maven y Java 25
FROM maven:3.9-eclipse-temurin-25 AS build
WORKDIR /build
COPY pom.xml .
RUN mvn -q -B dependency:go-offline
COPY src src
RUN mvn -q -B package -DskipTests

# 2) Imagen final, solo con el JRE y el jar
FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build /build/target/*.jar app.jar
# Fotos de evidencia de los datos de ejemplo (la BD guarda la ruta database/evidencias-demo/...)
COPY database/evidencias-demo database/evidencias-demo

# El plan gratuito de Render tiene 512 MB de RAM
ENV JAVA_OPTS="-Xmx320m -XX:+UseSerialGC"
EXPOSE 8080
CMD ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
