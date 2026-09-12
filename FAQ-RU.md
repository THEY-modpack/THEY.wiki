# - Лагает, у меня слабый пк/ноут
Большую часть рендеринга (Видеокарта) забирают:

1. Mo' Bends

2. 3dSkinLayers

Просто выключите или удалите их из сборки

# Установка на сервер
Лагает игра? или у вас слабый проц? - разгрузите серверную часть сборки на сервер!

<details>
 <summary>

### Бесплатный хостинг (https://play.hosting), или любой другой

 </summary>
</details>

<details>
 <summary>

  ### Если у вас есть 2-й комп

 </summary>

1. Скачать сборку с суффиксом **"serv"** из [Релизов](https://github.com/THEY-modpack/THEY/releases) или Бета версию через Powershell:
```

```
  1.1. *Для **Релиз** версии распаковать сборку и запустить ?ИНСТАЛЛЕР?*

2. Скачать [Cleanroom](https://github.com/CleanroomMC/Cleanroom/releases) (который `installer.jar`)
3. Запустить **Cleanroom Installer** → **Install Server** → выбрать папку сервера → **OK** (**! Для установки нужен zapret + [домены](https://github.com/seeedl1ng/THEY/wiki/%C2%A0Zapret) или VPN**)
4. Скачать **Radmin VPN**: https://www.radmin-vpn.com/ru > Создайте сеть > Пригласите друзей
5. Заменить 4 параметра в `start.ps1`:

* `$Java = "..."` - путь до вашей `java.exe`

* `-Xmx` - максимальное значение ОЗУ

* `-Xms` - начальный размер ОЗУ

> ⚠️ Оставьте `-Xms` и `-Xmx` одинаковыми

* `cleanroom-[версия]-alpha.jar` - имя ядра Cleanroom.jar

---

<details>
 <summary>Подробнее о других аргументах:</summary>
  <sub>

 

* `-XX:+UseZGC` - сборщик мусора ZGC, эффективен при выделенных 4+ ГБ ОЗУ

 

* `-XX:+UseCompactObjectHeaders` - Уменьшает размер заголовков объектов в памяти (В будущих версиях ожидается, что она будет включена по умолчанию)

 

* `-XX:+PerfDisableSharedMem` - Отключает старый `hsperfdata` интерфейс JVM, используемый старыми диагностическими инструментами (VisualVM/jstat). Лучше используйте Flare

 

* `--enable-native-access=ALL-UNNAMED` `--add-opens=java.base/java.lang=ALL-UNNAMED` `--add-opens=java.base/sun.nio.ch=ALL-UNNAMED` - Требуется для совместимости с Java 25-26

 

* `-Dlog4j.configurationFile=config/log4j2.xml` - использует пользовательскую конфигурацию Log4j2 (цветной вывод и форматирование логов, из config/log4j2.xml)

 

* `nogui` - отключает графический интерфейс консоли (если ядро поддерживает GUI)

 

* `Pause` - После остановки сервера "Press Enter to continue..."

  </sub>
</details>

---

6. Запустить `start.ps1`
> Чтобы выключить сервер, введите `stop` в консоли

</details>