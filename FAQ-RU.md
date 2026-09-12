# - Лагает, у меня слабый пк/ноут
Большую часть рендеринга (Видеокарта) забирают:

1. Mo' Bends

2. 3dSkinLayers

Просто выключите или удалите их из сборки

# Установка на сервер
Лагает игра? или у вас слабый проц? - разгрузите серверную часть сборки на сервер!

<details>
 <summary>

### Бесплатный хостинг [Play.Hosting](https://play.hosting/) или любой другой

 </summary>
</details>

<details>
 <summary>

  ### Если у вас есть 2-й комп

 </summary>

1) Скачать сборку с суффиксом "serv" из [релизов](https://github.com/THEY-modpack/THEY/releases)
2) Скачать [Cleanroom](https://github.com/CleanroomMC/Cleanroom/releases) (который installer.jar)
3) Запустить Cleanroom...installer.jar > Install server > Выбрать папку с сервером > OK (**! Для установки нужен [zapret](https://github.com/Flowseal/zapret-discord-youtube/releases) или VPN**)
4) Скачать Radmin VPN https://www.radmin-vpn.com/ru > Создайте сеть > Пригласите друзей
5) Создать start.bat и прописать в нём параметры запуска:

**Пример:**
```
"C:\Program Files\Eclipse Adoptium\jre-26.0.2.10-hotspot\bin\java" -Xmx5G -Xms5G -jar cleanroom-0.5.8-alpha.jar nogui 
pause
```
Первые кавычки - путь до java.exe

-Xmx - максимальное значение ОЗУ

-Xms - сколько ты выделяешь ОЗУ

> /\ Оба этих значения ставьте одинаковыми

"название_ядра".jar - имя файла сервера.jar

nogui - отключает графический интерфейс консоли (если ядро поддерживает GUI)

pause - останавливает тики, если на сервере нет игроков

6) Запустить start.bat (чтобы выключить сервер пропиши stop в консоли)

</details>