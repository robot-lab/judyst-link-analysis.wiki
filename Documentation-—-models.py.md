## class DocumentHeader

* Базовый класс для подклассов `Header` и `DuplicateHeader`.

* Экземпляр хранит данные о документе, например, решение суда.

***

## class Header(DocumentHeader)

* Осуществляет хранение данных о документе, идентификатор которого уникален.

***

## class DuplicateHeader(DocumentHeader)

* Осуществляет хранение данных о документе, идентификатор которого не является уникальным

## append()

* Добавить экземпляр заголовка класса, который содержит данные о дублированном документе в `self.header_list`

#### Объявление

* `def append(self, docType: str, title: str, releaseDate: datetime.date, sourceUrl: str, textSourceUrl: str)`

#### Параметры
1. self - представление класса;
2. docType -  тип документа, который будет добавлен в список;
3. title - заголовок документа, который будет добавлен в список;
4. releaseDate - дата документа, который будет добавлен в список;
5. sourceUrl - URL-адрес текстового документа, который будет добавлен в список;
6. textLocation - место расположения текста, по умолчанию = None.

***

## class Link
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
* `def check_header(self, header: DataType)`
#### Параметры
1. self - представление класса.
2. header - тип данных заголовка
#### Возвращает
1. True, если тип данных корректный, либо None, иначе False

## get_filtered_headers
* Фильтрация словаря заголовков
#### Объявление
* `def get_filtered_headers(self, headersDict)`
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
***
## class IterableLinkGraph(LinkGraph)
*