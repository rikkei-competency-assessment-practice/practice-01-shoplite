# --- Giai đoạn 1: Build (có Gradle và JDK 17) ---
FROM gradle:8.10.2-jdk17 AS build
WORKDIR /src

COPY build.gradle settings.gradle ./
COPY src ./src

RUN gradle bootJar --no-daemon

# --- Giai đoạn 2: Runtime (chỉ có JRE 17 + file jar) ---
FROM eclipse-temurin:17-jre-jammy
WORKDIR /app

# Tạo group và user thường tên 'app' (trên Ubuntu/Debian dùng groupadd/useradd -r)
RUN groupadd -r app && useradd -r -g app app

COPY --from=build /src/build/libs/shoplite.jar app.jar

USER app

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]