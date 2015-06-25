# Сборка под Android

Инструкция применима к Ren'Py 6.99.4.467.

## Первичная настройка

1. В главном окне Ren'Py выбираем [Build Distributions -> Android](http://i.imgur.com/9YLWYDO.png)
2. Соглашаемся на [установку RAPT](http://i.imgur.com/A3zYtVF.png)
3. После установки RAPT в появившемся меню выбираем ["Install SDK & Create Keys"](http://i.imgur.com/szLdogs.png)
4. После установки Android SDK [нас спросят](http://i.imgur.com/MhjjiXy.png) желаем ли мы создать ключ. Необходимо ответить "Yes".
5. [Затем спросят](http://i.imgur.com/lQitZu9.png) сделали ли мы бекап ключа. Отвечаем "Yes". Бекап ключа сделать необходимо. Это очень важно. Если ключ потеряется и  вы попытаетесь подписать игру другим ключом, то пользователь не сможет обновить игру предварительно её не удалив. Ключ находится в файле android.keystore, который располагается в папке с RAPT.
6. Теперь зададим параметры приложения, для этого жмём на [пункт меню Configure](http://i.imgur.com/Sl45u4z.png).
7. Задаём [полное имя приложения](http://i.imgur.com/5hO3VSC.png)
8. Затем [краткое имя приложения](http://i.imgur.com/wPemBBs.png)
9. Далее, [название пакета](http://i.imgur.com/eJoORwo.png)
10. [Версию приложения](http://i.imgur.com/Q7ywR2U.png) и затем [номер билда](http://i.imgur.com/EmzJOQJ.png). Для корректного обновления номер билда необходимо увеличивать как минимум с каждым релизом.
11. Выбираем [ландшафтный режим экрана](http://i.imgur.com/JCixNz6.png)
12. IAP нет, поэтому в списке магазинов [выбираем Neither](http://i.imgur.com/IsjGqhZ.png)
13. На вопрос о создании expansion APK [отвечаем No](http://i.imgur.com/TzLkGwI.png)
14. Версия [Android — 4.0](http://i.imgur.com/vHVMntW.png)
15. Разрешаем приложению [подключаться к интернету](http://i.imgur.com/O0cgB39.png)

## Kostyli time

Вероятно, есть лучшее решение, но пока оно не найдено используется костыль. 

В папке rapt необходимо найти файл whitelist.txt и добавить в самый конец строку

```
/game/pythoncode/*.py
```

Без этого RAPT при сборке не добавляет папку pythoncode в apk.