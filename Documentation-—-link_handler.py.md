## _sentenceSeparator

* Разделяет предложения.

#### Объявление

* `def _sentenceSeparator(text: str)`

#### Параметры

1. text — текст, который необходимо разделить.

#### Возвращает

1. `sentencePattern.finditer(text)`

***

# class _KsrfParser

* Парсит данные с сайта ksrf.ru.

## get_rough_links

* Начальная обработка постановлений.

#### Объявление

* `def get_rough_links(cls, header: Header, sentenceMatchObjects: list)`

#### Параметры

1. header — представление класса `models.Header`
2. sentenceMatchObjects — объекты сопоставления предложений.

#### Возвращает

1. `{header: roughLinks}`

## get_clean_links

* Конечная обработка ссылок на постановления.

#### Объявление

* `def get_clean_links(
            cls,
            collectedLinks: Dict[Header, List[RoughLink]],
            courtSiteContent: Dict[str, Header],
            courtPrefix: str)`

#### Параметры

1. collected_links — словарь со списком представления класса `RoughLink` как элемент и представление класса `Header` как ключ.
2. court_site_content — словарь с представлением класса `DocumentHeader` как элемент и строкой uid как ключ.
3. courtPrefix — префикс суда.

#### Возвращает

`Tuple[Dict[Header, List[CleanLink]], Dict[Header, List[RoughLink]]]` — обработанные ссылки на постановления.

## parse

* Процесс парсинга данных с сайта.

#### Объявление

* `def parse(
            cls, header: Header, sentenceMatchObjects: list,
            headersBase: Dict[str, Header],
            supertype: str)`

#### Параметры

1. header — представление класса `models.Header`.
2. sentenceMatchObjects — объекты сопоставления предложений.
3. headersBase — база заголовков.
4. supertype — супертип.

#### Возвращает

1.`cleanLinks: Dict[Header, CleanLink]` — словарь с обработанными ссылками на постановления.

***

## parse

* Получение распарсенных данных.

#### Объявление

* `def parse(headersToParsing: Dict[str, Header], headersBase: Dict[str, Header],
          supertypes: Set[str])`

#### Параметры

1. headersToParsing — словарь заголовков для парсинка.
2. headersBase — словарь базы заголовков.
3. supertypes — супертипы.

#### Возвращает

1. `allCleanLinks: Dict[Header, CleanLink]`

## get_link_graph

* Получаем граф связей постановлений.

#### Объявление

* `def get_link_graph(checkedLinks: Dict[Header, List[CleanLink]])`

#### Параметры

1. checkedLinks — словарь со списком представлений класса `CleanLink` как элемент и строка uid документа как ключ.

#### Возвращает

1. Представление класса `linkGraph`