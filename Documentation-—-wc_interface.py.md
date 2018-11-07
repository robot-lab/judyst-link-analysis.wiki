## init

* Инициализация источников web_crawler'а.

#### Объявление

* `def init(folderName:String, databaseSource=None)`

#### Параметры

1. folderName — имя папки, по умолчанию = ''
2. databaseSource — источник базы данных.

## get_all_headers

* Получение всех заголовков заданного супертипа.

#### Объявление

* `def get_all_headers(sendRequestToUpdatingHeadersInBaseFromSite:Bool, whichSupertypeUpdateFromSite=None)`

#### Параметры

1. sendRequestToUpdatingHeadersInBaseFromSite — посылать ли запрос на обновление заголовков в базе данных, по умолчанию = False.
2. whichSupertypeUpdateFromSite — какие супертипы обновлять с сайта.

#### Возвращает

headers — заголовки.

## get_text

* Получение текста постановления по заданному uid.

#### Объявление

* `def get_text(uid:String)`

#### Параметры

1. uid — номер постановления.

#### Возвращает

text — текст постановления.