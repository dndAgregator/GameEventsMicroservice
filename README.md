# GameEventsMicroservice

Сервис проведения игр в GatherForge.

Он начинает работать после того, как игровая сессия была создана
и запланирована. Сервис хранит текущее состояние игры и изменения,
которые происходят с персонажами во время сессии.

## Что делает сервис

- получает информацию о запланированной игре;
- создаёт игру и сохраняет её участников;
- запускает и завершает игру;
- хранит текущий статус игры;
- обрабатывает изменения персонажей;
- работает с событиями через Kafka.

## Стек

.NET 8, ASP.NET Core, PostgreSQL, gRPC, Kafka, Protobuf,
Swagger, Docker Compose.

## Связанные сервисы

- [ScheduleMicroService](https://github.com/GatherForge/ScheduleMicroService)
  — отправляет информацию о запланированной игре;
- [Gateway](https://github.com/GatherForge/Gateway)
  — принимает внешние запросы к сервису;
- [UserControllerMicroService](https://github.com/GatherForge/UserControllerMicroService)
  — хранит данные пользователей и персонажей.

## Локальный запуск

Запуск PostgreSQL и Kafka:

```bash
docker compose up -d postgres zookeeper kafka
```

Запуск самого сервиса:

```bash
dotnet restore GameEventMicroservice.sln
dotnet run --project src/GameEventMicroservice/GameEventMicroservice.csproj
```

Настройки подключений находятся в файле:

`src/GameEventMicroservice/appsettings.Local.json`
