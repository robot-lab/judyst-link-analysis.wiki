## class DocumentHeader
*

***
## class Header(DocumentHeader)
*

***
## class DuplicateHeader(DocumentHeader)
*
## append()
* Добавляет заголовок в список заголовков
#### Объявление
* `def append(self, docType: DataType, title: str, date: str, sourceUrl: str, textLocation: str)`
#### Параметры
1. self - представление класса
2. docType - тип документа
3. title - название документа
4. date - дата
5. sourceUrl - url источника данных
6. textLocation - место расположения текста, по умолчанию = None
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