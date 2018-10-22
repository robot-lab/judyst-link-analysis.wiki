# api_module.py
## save_headers(headers, filename)
* Сохранение заголовков постановлений в файл

#### Объявление
* `def save_headers(headers: str, filename: JSON)`

#### Параметры
1. filename - имя файла, в который сохраняем заголовки
2. headers - заголовки, которые сохраняем

## collect_headers(HEADERS_FILE_NAME, countOfPage)
* Загрузка и сохранение заголовков в файл

#### Объявление
* `def collect_headers(HEADERS_FILE_NAME: str, countOfPage: int)`

#### Параметры
1. HEADERS_FILE_NAME - имя файла, в который сохраняем заголовки
2. countOfPage - количество страниц, с которых мы загружаем заголовки

#### Возвращает
headers: JSON


## load_headers(filename)
* Загрузка сохраненных ранее заголовков
#### Объявление
* `def load_headers(filename: str)`

#### Параметры
1. filename - имя файла, из которого загружаем заголовки

#### Возвращает
JSON объект в формате {uid:{'date':'date', title:'title', url:'web uri or filename'}}


## check_files_for_headers(headers, folder)
* Поиск документов по заданным заголовкам и замена в JSON объекте 'url':'web url' на 'url':'filename'
#### Объявление
* `def check_files_for_headers(headers: JSON, folder: str)`
#### Параметры
1. headers - заголовки файлов
2. folder - папка, где сохранены файлы

## load_files_for_headers(headers, folder)
* Загрузка файлов с заданными заголовками
#### Объявление
* `def load_files_for_headers(headers: JSON, folder: str)`
#### Параметры
1. headers - заголовки файлов
2. folder - папка, где сохранены файлы


## load_graph(file_name)
* Загрузка сохраненного графа по заданному имени файла
#### Объявление
* `def load_graph(file_name: str)`
#### Параметры
1. file_name - имя файла, который содержит граф
#### Возвращает
Объект graph в формате [[nodes], [edges: [from, to]]


##load_and_visualize(filename='graph.json')
* Загрузка графа из файла и визуальное представление его
#### Объявление
* `def load_and_visualize(filename: str)`
#### Параметры
1. filename - имя файла, который содержит граф


## get_headers_between_dates(headers, firstDate, lastDate)
* Поиск заголовков в промежутке между заданными датами
#### Объявление
* `def get_headers_between_dates(headers: JSON, firstDate: str, lastDate: str)`
#### Параметры
1. headers - заголовки файлов
2. firstDate - начало отсчета времени публикации документа
3. lastDate - конец отсчета времени публикации документа
#### Возвращает
Словарь usingHeaders, содержащий данные об удовлетворяющих нам документов


## process_period(firstDate, lastDate, graphOutFileName='graph.json',
                   showPicture=True, isNeedReloadHeaders=False)
* Сбор заголовков решений за определенный временной промежуток и презентация визуального графа пользователю
#### Объявление
* `def process_period(firstDate: str, lastDate: str, graphOutFileName: str,
                   showPicture: Bool, isNeedReloadHeaders: Bool)`
#### Параметры
1. firstDate -  начало отсчета времени публикации документа
2. lastDate - конец отсчета времени публикации документа
3. graphOutFileName - имя файла, содержащего граф
4. showPicture - значение, показывать ли граф 
5. isNeedReloadHeaders - значение, обновлять ли заголовки файлов

## start_process_with(uid, depth, headers=None,
                       graphOutFileName='graph.json',
                       isShowPicture=True, isNeedReloadHeaders=False,
                       visualizerParameters=(20, 1, (40, 40)))
* Начало процесса обработки решений с заданной глубиной рекурсии 
#### Объявление
* `def start_process_with(uid: str, depth: int, headers=None,
                       graphOutFileName: str,
                       isShowPicture: Bool, isNeedReloadHeaders: Bool,
                       visualizerParameters=(20, 1, (40, 40))):`
#### Параметры
1. uid - заголовок 
2. depth - глубина рекурсии
3. headers - заголовки файлов
4. graphOutFileName - имя файла, содержащего граф
5. isShowPicture - значение, показывать ли граф 
6. isNeedReloadHeaders - значение, обновлять ли заголовки файлов
7. visualizerParameters - размеры графа в формате: (int, int, (int, int)))



## 
* 
#### Объявление
*
#### Параметры
1.
#### Возвращает