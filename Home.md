### Немного об виртуальном окружении

создать виртуальное окружение можно командой `python3 -m venv .venv`

активируем его `source .venv/bin/activate`

запуск в такой конструкции через терминал `pytest tests --browser=chrome`

## Allure notification 

[allure-notification repo](https://github.com/qa-guru/allure-notifications)  

Allure notifications
Allure notifications - это библиотека, позволяющая выполнять автоматическое оповещение о результатах прохождения автотестов, которое направляется в нужный вам мессенджер (Telegram, Slack, Skype, Email, Mattermost, Discord, Loop, Rocket.Chat).

Languages: 🇬🇧 🇫🇷 🇷🇺 🇺🇦 🇧🇾 🇨🇳

## Содержание  
[Принцип работы](https://github.com/qa-guru/allure-notifications#%D0%9F%D1%80%D0%B8%D0%BD%D1%86%D0%B8%D0%BF)  
[Как выглядят оповещения](https://github.com/qa-guru/allure-notifications#%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D1%8B)  
[Как использовать в своем проекте:](https://github.com/qa-guru/allure-notifications#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0)  
[для запуска локально](https://github.com/qa-guru/allure-notifications#%D0%9B%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE)  
[для запуска из Jenkins](https://github.com/qa-guru/allure-notifications#Jenkins)  
[Особенности заполнения файла config.json в зависимости от выбранного мессенджера](https://github.com/qa-guru/allure-notifications#config)  
Принцип работы  
По итогам выполнения автотестов генерируется файл summary.json в папке allure-report/widgets. Этот файл содержит общую статистику о результатах прохождения тестов, на основании которой как раз и формируется уведомление, которое отправляет бот (отрисовывается диаграмма и добавляется соответствующий текст).


Пример файла summary.json

```python
{
  "reportName" : "Allure Report",
  "testRuns" : [ ],
  "statistic" : {
    "failed" : 182,
    "broken" : 70,
    "skipped" : 118,
    "passed" : 439,
    "unknown" : 42,
    "total" : 851
  },
  "time" : {
    "start" : 1590795193703,
    "stop" : 1590932641296,
    "duration" : 11311,
    "minDuration" : 7901,
    "maxDuration" : 109870,
    "sumDuration" : 150125
  }
}
```

Как выглядят оповещения  
Пример оповещения в Telegram  


## Как использовать в своем проекте  
## Для запуска локально  
Для локальной отладки нужно установить java (для запуска в Jenkins она не понадобится)  
Создать в корне проекта папку *notifications*.  
[Скачать](https://github.com/qa-guru/allure-notifications/releases)   
актуальную версию файла `allure-notifications-version.jar`, и разместить его в папке `notifications` в своем проекте.  
В папке `notifications` создать файл `config.json` со следующей структурой (оставить раздел base и тот мессенджер, на который требуется отправлять оповещения):  
```python
{
  "base": {
    "logo": "",
    "project": "",
    "environment": "",
    "comment": "",
    "reportLink": "",
    "language": "ru",
    "allureFolder": "",
    "enableChart": false
  },
  "telegram": {
    "token": "",
    "chat": "",
    "replyTo": ""
  },
  "slack": {
    "token": "",
    "chat": "",
    "replyTo": ""
  },
  "mattermost": {
    "url": "",
    "token": "",
    "chat": ""
  },
  "rocketChat" : {
    "url": "",
    "auth_token": "",
    "user_id": "",
    "channel": ""
   },
  "skype": {
    "appId": "",
    "appSecret": "",
    "serviceUrl": "",
    "conversationId": "",
    "botId": "",
    "botName": ""
  },
  "mail": {
    "host": "",
    "port": "",
    "username": "",
    "password": "",
    "securityProtocol": null,
    "from": "",
    "recipient": ""
  },
  "discord": {
    "botToken": "",
    "channelId": ""
  },
  "loop": {
    "webhookUrl": ""
  },
  "proxy": {
    "host": "",
    "port": 0,
    "username": "",
    "password": ""
  }
}
```
Блок proxy используется если нужно указать дополнительную конфигурацию proxy.  


Заполнить в файле `config.json` блок base: 
Пример заполнения блока `base`:  

```python
"base": {
    "project": "some project",
    "environment": "some env",
    "comment": "some comment",
    "reportLink": "",
    "language": "en",
    "allureFolder": "build/allure-report/",
    "enableChart": true,
    "logo": "logo.png",
    "durationFormat": "HH:mm:ss.SSS"
}
```
Порядок заполнения:  

`project`, `environment`, `comment` - имя проекта, название окружения и произвольный комментарий.  
`reportLink` - ссылка на Allure report с результатами прохождения автотестов (целесообразно заполнять при запуске автотестов из Jenkins - об этом ниже).  
`language` - язык, на котором будет сформирован текст для оповещения (варианты: en / fr / ru / ua / by / cn). 
`allureFolder` - путь к папке с результатами работы Allure.  
`enableChart` - требуется ли отображать диаграмму (варианты: true / false).  
`logo` - путь к файлу с логотипом (если заполнено, то в левом верхнем углу диаграммы будет отображаться соответствующий логотип).  
`durationFormat` (optional, default value is `HH:mm:ss.SSS`) - specifies the desired output format for tests duration.  

Заполнить в файле `config.json` блок с информацией о выбранном мессенджере: [особенности заполнения файла config.json в зависимости от выбранного мессенджера](https://github.com/qa-guru/allure-notifications#config)  

Чтобы было что отправлять первый раз надо сгенерировать отчет после запуска тестов, а именно папку `allure-report` и главный файл в подпапках `summary.json` для этого в терминале локально запустить код:  
```
allure generate allure-results
```

будет сгенерирована папка `allure-report` со всеми подпапками исходя из прогонов тестов и дальше уже команда `java`:  

Выполнить в терминале следующую команду:  

```
java "-DconfigFile=notifications/config.json" -jar notifications/allure-notifications-4.2.1.jar
```
Примечание:  

на момент запуска уже должен быть сформирован файл `summary.json`  
в тексте команды нужно указать ту версию файла jar, которую вы скачали на предыдущих шагах  
В результате будет сформировано оповещение с результатами прохождения автотестов и направлено в выбранный мессенджер.  

Для запуска из Jenkins  
Перейти в настройки сборки в Jenkins  
В разделе Сборка нажать кнопку Добавить шаг собрки, в появившемся меню выбрать `Create/Update Text File`  

Заполнить следующим образом:  
![](https://github.com/MDN78/qa_guru_python_10_13/blob/jenkins_new_options/asset/step_2.PNG)

Примечание:

Общая информация о заполнении блока base описана [в этом разделе](https://github.com/qa-guru/allure-notifications#Base)  
В следующих параметрах в качестве значений указываем переменные: "project": "${JOB_BASE_NAME}" и "reportLink": "${BUILD_URL}". При формировании уведомления в данных полях будут указаны название JOB и ссылка на BUILD в Jenkins.
Особенности заполнения файла config.json в зависимости от выбранного мессенджера описаны [в этом разделе](https://github.com/qa-guru/allure-notifications#config)
В разделе Послесборочные операции нажать кнопку Добавить шаг после собрки, в появившемся меню выбрать Post build task


В поле Script указываем следующее:
```
cd ..
FILE=allure-notifications-4.2.1.jar
if [ ! -f "$FILE" ]; then
   wget https://github.com/qa-guru/allure-notifications/releases/download/4.2.1/allure-notifications-4.2.1.jar
fi
```
![](https://github.com/MDN78/qa_guru_python_10_13/blob/jenkins_new_options/asset/step_3.PNG)  
Примечание: В этом скрипте мы переходим на папку выше, если там нет jar файла, то скачиваем его. Необходимо указать [актуальную версию файла jar](https://github.com/qa-guru/allure-notifications/releases)

Нажимаем Add another task и во втором поле Script указываем следующее:

```
java "-DconfigFile=notifications/config.json" -jar ../allure-notifications-4.2.1.jar
```
Сохраняем изменения настроек и запускаем автотесты. По завершении в мессенджер будет направлено уведомление о результатах.  
Особенности заполнения файла `config.json` в зависимости от выбранного мессенджера  
- [Telegram config](https://github.com/qa-guru/knowledge-base/wiki/11.-%D0%A2%D0%B5%D0%BB%D0%B5%D0%B3%D1%80%D0%B0%D0%BC-%D0%B1%D0%BE%D1%82.-%D0%9E%D1%82%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D1%8F%D0%B5%D0%BC-%D1%83%D0%B2%D0%B5%D0%B4%D0%BE%D0%BC%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BE-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%B0%D1%85-%D0%BF%D1%80%D0%BE%D1%85%D0%BE%D0%B6%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F-%D1%82%D0%B5%D1%81%D1%82%D0%BE%D0%B2)
- [Slack config](https://github.com/qa-guru/allure-notifications/wiki/Slack-configuration)  
- [Email config](https://github.com/qa-guru/allure-notifications/wiki/Email-configuration)  
- [Skype config](https://github.com/qa-guru/allure-notifications/wiki/Skype-configuration)  
- [Mattermost config](https://github.com/qa-guru/allure-notifications/wiki/Mattermost-configuration)  
