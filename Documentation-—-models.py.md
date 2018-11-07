## class DocumentHeader

* Базовый класс для подклассов `Header` и `DuplicateHeader`.

* Экземпляр хранит данные о документе, например, решение суда.

## convert_from_dict

* Преобразование словаря в экземпляр подкласса класса DocumentHeader

#### Объявление

* `def convert_from_dict(key: str, oldFormatHeader: dict)`

#### Параметры

1. key -  ключ, связанный с `oldFormatHeader`;
2. oldFormatHeader - Словарь, который хранит данные о документе.

#### Возвращает

`Header.convert_from_dict(key, oldFormatHeader)` Экземпляр одного из подклассов (Header или DuplicateHeader)

***

## class Header(DocumentHeader)

* Осуществляет хранение данных о документе, идентификатор которого уникален.

## convert_to_dict

* Преобразование экземпляра в словарь, который сохраняет все значения атрибутов экземпляра.

#### Объявление

* `def convert_to_dict(self)`

#### Параметры

1. self — представление класса.

#### Возвращает

`dictFormatHeader:Dict[str, str]` - словарь, содержаний значения атрибутов экземпляра.

## convert_from_dict

* Преобразование словаря в экземпляр собственного класса.
* Вызывается из суперкласса методом `iterface` с тем же именем.

#### Объявление

* `def convert_from_dict(key: str, oldFormatHeader: dict)`

#### Параметры

1. key -  ключ, связанный с `oldFormatHeader`;
2. oldFormatHeader - Словарь, который хранит данные о документе.

#### Возвращает

`Header(docID, supertype, docType, title, releaseDate, textSourceUrl)` — экземпляр собственного класса

***

## class Link

*

***

## class Positions

*

***

## class RoughLink(Link)

*

***

## class CleanLink(Link)

* 

***

## class HeadersFilter()

*

## check_header(self, header)

* Проверяет заголовок на соответствие типу данных

#### Объявление

* `def check_header(self, header: Header)`

#### Параметры

1. self - представление класса.
2. header - тип данных заголовка

#### Возвращает

1. True, если тип данных корректный, либо None, иначе False

## get_filtered_headers

* Фильтрация словаря заголовков

#### Объявление

* `def get_filtered_headers(self, headersDict: Dict[str, Header])`

#### Параметры

1. self — представление класса;
2. headersDict — словарь заголовков.

#### Возвращает

1. resultDict - отфильтрованный словарь заголовков

***

## class GraphNodesFilter(HeadersFilter)

*

***

## class GraphEdgesFilter()

*

***

## class LinkGraph

*