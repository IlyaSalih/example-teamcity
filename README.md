# Домашнее задание TeamCity

## Инфраструктура

В Yandex Cloud развёрнуты три виртуальные машины:

| Хост | Назначение |
|---|---|
| `teamcity-server` | TeamCity Server, запущен в Docker из образа `jetbrains/teamcity-server` |
| `teamcity-agent` | TeamCity Build Agent, запущен в Docker из образа `jetbrains/teamcity-agent` |
| `nexus-01` | Nexus Repository OSS 3.14.0, установлен Ansible-playbook из репозитория Netology |

TeamCity Agent подключён к серверу через переменную `SERVER_URL` и авторизован в разделе **Agents**.

Для учебного стенда TeamCity использует встроенную базу HSQLDB. В Nexus для репозитория `maven-releases` включена политика **Allow redeploy**, чтобы повторные сборки одной версии проекта не завершались ошибкой.

## Подключение проекта

Проект TeamCity создан из fork репозитория `aragastmatb/example-teamcity`.

Конфигурация сборки была создана через **Autodetect build steps**. После первоначальной проверки Maven настроены два отдельных шага.

## Логика сборки

Сборка запускается VCS Trigger при изменениях во всех отслеживаемых ветках. Выполнение Maven-шагов зависит от параметра `teamcity.build.branch`:

| Ветка | Шаг | Команда |
|---|---|---|
| `master` | `Maven deploy master` | `mvn clean deploy` |
| Остальные ветки | `Maven test other branches` | `mvn clean test` |

Условия шагов:

- `deploy`: `teamcity.build.branch equals master`;
- `test`: `teamcity.build.branch does not equal master`.

Таким образом, feature-ветки запускают только тесты и не публикуют артефакты в Nexus, а сборка `master` выполняет deploy.

## Публикация в Nexus

Данные для подключения к Nexus сохранены в файле Maven `settings.xml`, который загружен в TeamCity под именем `nexus-settings`.

В `pom.xml` настроен `distributionManagement`:

```xml
<distributionManagement>
    <repository>
        <id>nexus</id>
        <url>http://89.169.131.181:8081/repository/maven-releases</url>
    </repository>
</distributionManagement>
```

После успешной сборки `master` артефакт доступен в Nexus:

```text
Browse → maven-releases → org → netology → plaindoll → 0.0.2
```

Публикуемые файлы:

```text
plaindoll-0.0.2.jar
plaindoll-0.0.2.pom
```

## Артефакты TeamCity

В настройках build configuration указан путь:

```text
target/plaindoll-*.jar
```

После сборки `master` итоговый JAR-файл доступен для скачивания во вкладке **Artifacts** сборки TeamCity.

## Изменения в Java-коде

В ветке `feature/add_reply` добавлен новый метод класса `Welcomer`:

```java
public String sayHunterReply() {
    return "Stay strong, brave hunter.";
}
```

В `WelcomerTest` добавлен тест, проверяющий наличие слова `hunter` в ответе метода:

```java
@Test
public void welcomerSaysNewHunterReply() {
    assertThat(welcomer.sayHunterReply(), containsString("hunter"));
}
```

Сборка feature-ветки завершилась успешно: **6 тестов пройдено**, шаг deploy был пропущен. После этого изменения внесены в `master` через Pull Request и Merge.

## Versioned Settings

В TeamCity включено хранение настроек проекта в Git.

Конфигурация находится в каталоге:

```text
.teamcity/
```

Основной файл:

```text
.teamcity/settings.kts
```

В нём сохранены:

- VCS root;
- VCS Trigger;
- Maven-шаги `clean deploy` и `clean test`;
- условия выполнения шагов по имени ветки;
- правило публикации артефактов `target/plaindoll-*.jar`.

## Проверка результата

1. Открыть успешную feature-сборку и убедиться, что выполнен только `mvn clean test`, все 6 тестов пройдены.
2. Открыть успешную сборку `master` и убедиться, что выполнен `mvn clean deploy`, а шаг для остальных веток пропущен.
3. Во вкладке **Artifacts** сборки `master` скачать `plaindoll-0.0.2.jar`.
4. Проверить наличие JAR и POM в Nexus `maven-releases`.
5. Убедиться, что `.teamcity/settings.kts` на ветке `master` содержит итоговые настройки сборки.
6. Убедиться, что новый метод и тест присутствуют на `master`.

## Структура проекта

```text
.
├── .teamcity/
│   └── settings.kts
├── pom.xml
├── README.md
└── src
    ├── main/java/plaindoll/
    │   ├── HelloPlayer.java
    │   └── Welcomer.java
    └── test/java/plaindoll/
        └── WelcomerTest.java
```
