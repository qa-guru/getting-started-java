## Результаты прогона тестов

В последнем выполнении (01 / 12 / 2026) тесты прошли успешно:

```
Running org.junit.jupiter.engine.JupiterTestEngine

[INFO] BUILD SUCCESSFUL in 9s
[INFO] 2 actionable tasks: 2 executed
```

### Данные о проекте
- **Название**: getting‑started‑java
- **Структура**: 
  - `src/main/java` – исходный код (пока не используется)
  - `src/test/java` – тесты, включающий `SearchTests.java`
- **Зависимости** (test‑classpath):
  - `com.codeborne:selenide:7.18.2`
  - `org.junit.jupiter:junit-jupiter:6.1.3`
  - `org.junit.platform:junit-platform-launcher` (runtime only)
- **Gradle**: 8.7 (wrapper в `gradle-8.7/`)
- **Java**: 21 (от `JAVA_HOME`)
- **Папки, игнорируемые git**: `.gradle/`, `gradle-8.7/`, `gradle/`, `build/`, `*.jar`, `gradle-8.7.zip`

### Примечание
- Тест использует Selenide и Chrome WebDriver. Убедитесь, что `chromedriver` доступен в `PATH`.
- При возникновении ошибки `HTTP 429` при обращении к GitHub необходимо повторить попытку позже.
