# api_module.py

## save_headers()
* Сохранение заголовков постановлений в файл

#### Объявление
* `def save_headers(headers: JSON, filename: str)`

#### Параметры
1. filename - имя файла, в который сохраняем заголовки
2. headers - заголовки, которые сохраняем



## collect_headers()
* Загрузка и сохранение заголовков в файл

#### Объявление
* `def collect_headers(HEADERS_FILE_NAME: str, countOfPage: int)`

#### Параметры
1. HEADERS_FILE_NAME - имя файла, в который сохраняем заголовки, по умолчанию =  `os.path.join(DECISIONS_FOLDER_NAME, 'DecisionHeaders.json')`

2. countOfPage - количество страниц, с которых мы загружаем заголовки, по умолчанию = 3

#### Возвращает
1. headers: JSON



## load_headers()
* Загрузка сохраненных ранее заголовков
#### Объявление
* `def load_headers(filename: str)`

#### Параметры
1. filename - имя файла, из которого загружаем заголовки

#### Возвращает
1. JSON объект в формате `{uid:{'date':'date', title:'title', url:'web uri or filename'}}`



## check_files_for_headers()
* Поиск документов по заданным заголовкам и замена в JSON объекте 'url':'web url' на 'url':'filename'
#### Объявление
* `def check_files_for_headers(headers: JSON, folder: str)`
#### Параметры
1. headers - заголовки файлов
2. folder - папка, где сохранены файлы


## load_files_for_headers()
* Загрузка файлов с заданными заголовками
#### Объявление
* `def load_files_for_headers(headers: JSON, folder: str)`
#### Параметры
1. headers - заголовки файлов
2. folder - папка, где сохранены файлы



## load_graph()
* Загрузка сохраненного графа по заданному имени файла
#### Объявление
* `def load_graph(file_name: str)`
#### Параметры
1. file_name - имя файла, который содержит граф
#### Возвращает
1. Объект graph в формате `[[nodes], [edges: [from, to]]`



##load_and_visualize()
* Загрузка графа из файла и визуальное представление его
#### Объявление
* `def load_and_visualize(filename: str)`
#### Параметры
1. filename - имя файла, который содержит граф, по умолчанию = 'graph.json'



## get_headers_between_dates()
* Поиск заголовков в промежутке между заданными датами
#### Объявление
* `def get_headers_between_dates(headers: JSON, firstDate: str, lastDate: str)`
#### Параметры
1. headers - заголовки файлов
2. firstDate - начало отсчета времени публикации документа
3. lastDate - конец отсчета времени публикации документа
#### Возвращает
1. Словарь usingHeaders, содержащий данные об удовлетворяющих нам документов



## process_period()
* Сбор заголовков решений за определенный временной промежуток и презентация визуального графа пользователю
#### Объявление
* `def process_period(firstDate: str, lastDate: str, graphOutFileName: str,
                   showPicture: Bool, isNeedReloadHeaders: Bool)`
#### Параметры
1. firstDate -  начало отсчета времени публикации документа
2. lastDate - конец отсчета времени публикации документа
3. graphOutFileName - имя файла, содержащего граф, по умолчанию = 'graph.json'
4. showPicture - значение, показывать ли граф,  по умолчанию = True
5. isNeedReloadHeaders - значение, обновлять ли заголовки файлов, по умолчанию = False

## start_process_with()
* Начало процесса обработки решений с заданной глубиной рекурсии 
#### Объявление
* `def start_process_with(uid: str, depth: int, headers=None,
                       graphOutFileName: str,
                       isShowPicture: Bool, isNeedReloadHeaders: Bool,
                       visualizerParameters=(int, int, (int, int)))`
#### Параметры
1. uid - заголовок 
2. depth - глубина рекурсии
3. headers - заголовки файлов, по умолчанию = None
4. graphOutFileName - имя файла, содержащего граф, по умолчанию = 'graph.json'
5. isShowPicture - значение, показывать ли граф по умолчанию = True
6. isNeedReloadHeaders - значение, обновлять ли заголовки файлов по умолчанию = False
7. visualizerParameters - размеры графа в формате: (int, int, (int, int)), по умолчанию =(20, 1, (40, 40))
***


# final_analysis.py

## get_clean_links()
* Получение обработанных ссылок
#### Объявление
* def get_clean_links(collectedLinks: dict, courtSiteContent: dict)
#### Параметры
1. collectedLinks: dict - словарь с черновыми ссылками как значение и uid документа как ключ
2. courtSiteContent: dict  - словарь словарей,  `{'date': 'date_str', 'title': 'title_str', 'url': 'link_str'}` и ключ: uid документа
#### Возвращает
1. checkedLinks - словарь обработанных ссылок
2. rejectedLinks - словарь отклоненных ссылок


## get_link_graph()
* Получение графа по обработанным ссылкам
#### Объявление
* def get_link_graph(checkedLinks):
#### Параметры
1. checkedLinks - словарь подходящих ссылок, ключ: uid документа, значение: словарь из обработанных ссылок
#### Возвращает
1. tuple (vertices = [], edges = [(citing_decision_id, cited_decision_id, weight), (),...])

***
# models.py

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
1. True, если 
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
***
# rough_analysis.py

## get_rude_links()
* Получение черновых ссылок из файла
#### Объявление
* `def get_rude_links(pathToTextFile: str)`
#### Параметры
1. pathToTextFile - путь к файлу, в котором ищем ссылки
#### Возвращает
1. roughLinks - список черновых ссылок

## get_rude_links_for_multiple_docs()
* Разбиваем необработанные ссылки на отдельные файлы
#### Объявление
* def get_rude_links_for_multiple_docs(headers: JSON)
#### Параметры 
1. headers - заголовки документов
#### Возвращает
1. rudeLinks - словарь черновых ссылок

***


# visualizer.py

## visualize_link_graph()
* Показ графа ссылок
#### Объявление
* `def visualize_link_graph(graph, nodeSize=int, fontSize=int, pictureSize=(int, int))`
#### Параметры
1. graph - объект граф в формате `[[nodes], [edges: [from, to]]`
2. nodeSize - размер объекта на картинке графа, по умоланию = 2000
3. fontSize - размер шрифта у графа, по умолчанию = 9
4. pictureSize - кортеж размера картинки графа в дюймах, по умолчанию = (20, 20)