## Технологии

- **Язык:** Kotlin
- **БД:** Room
- **UI:** Jetpack Compose

## Архитектура: MVVM

Приложение построено по паттерну **MVVM** (Model–View–ViewModel):

- **Model** — данные и бизнес-логика: entities, DAO, Room, репозитории.
- **View** — UI: экраны Jetpack Compose, Activity/Fragment.
- **ViewModel** — хранит состояние экрана, связывает View и Model, переживает поворот экрана.

```mermaid
graph TD
    subgraph View["View (UI)"]
        Compose[Jetpack Compose экраны]
        Activity[Activity / Fragment]
    end

    subgraph ViewModel["ViewModel"]
        VM[ViewModel: состояние экрана]
    end

    subgraph Model["Model (данные)"]
        Repo[Repository]
        DAO[DAO]
        Room[(Room Database)]
        Entity[Entity: Transaction]
    end

    Compose --> Activity
    Activity -->|события пользователя| VM
    VM -->|StateFlow / LiveData| Activity
    VM --> Repo
    Repo --> DAO
    DAO --> Room
    Room --> Entity
    Entity --> Room
```