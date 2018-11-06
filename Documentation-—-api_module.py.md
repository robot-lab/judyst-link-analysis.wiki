## load_and_visualize
* Загружает сохраненный ранее граф из заданного файла.

#### Объявление
* `def load_and_visualize(pathTograph: String)`

#### Параметры
1. pathTograph - путь к графу, по умолчанию PATH_TO_JSON_GRAPH
`PATH_TO_JSON_GRAPH = os.path.join(RESULTS_FOLDER_NAME,JSON_GRAPH_FILENAME)
RESULTS_FOLDER_NAME = 'Results' 
JSON_GRAPH_FILENAME = 'graph.json'`


## process_period
* Выводит решения между заданными датами firstDate и lastDate.

#### Объявление
* `def process_period(
        firstDateOfDocsForProcessing=None, lastDateOfDocsForProcessing=None,
        supertypesForProcessing=None,
        docTypesForProcessing=None,
        firstDateForNodes=None, lastDateForNodes=None,
        nodesIndegreeRange=None, nodesOutdegreeRange=None,
        nodesSupertypes=None, nodesTypes=None,
        includeIsolatedNodes=True,
        firstDateFrom=None, lastDateFrom=None, docTypesFrom=None,
        supertypesFrom=None,
        firstDateTo=None, lastDateTo=None, docTypesTo=None,
        supertypesTo=None,
        weightsRange=None,
        graphOutputFilePath=PATH_TO_JSON_GRAPH, showPicture=False,
        takeHeadersFromLocalStorage=False,
        sendRequestToUpdatingHeadersInBaseFromSite=False,
        whichSupertypeUpdateFromSite=None)`
#### Параметры
1. firstDateOfDocsForProcessing — 
2. lastDateOfDocsForProcessing —
3. supertypesForProcessing —
4. docTypesForProcessing —
5. firstDateForNodes —
6. lastDateForNodes —
7. nodesIndegreeRange —
8. nodesOutdegreeRange —
9. nodesSupertypes — 
10. nodesTypes —
11. includeIsolatedNodes —
12. firstDateFrom —
13. lastDateFrom —
14. docTypesFrom —
15. supertypesFrom —
16. firstDateTo —
17. lastDateTo —
18. docTypesTo —
19. supertypesTo —
20. weightsRange —
21. graphOutputFilePath — по умолчанию PATH_TO_JSON_GRAPH
`PATH_TO_JSON_GRAPH = os.path.join(RESULTS_FOLDER_NAME,JSON_GRAPH_FILENAME)
RESULTS_FOLDER_NAME = 'Results' 
JSON_GRAPH_FILENAME = 'graph.json'`
22. showPicture — показывать ли граф
23. takeHeadersFromLocalStorage — брать ли заголовки из локального хранилища
24. sendRequestToUpdatingHeadersInBaseFromSite — посылать ли запрос на обновление заголовков в базе данных с сайта
25. whichSupertypeUpdateFromSite —
#### Возвращает
1. jsonLinks - ссылки на решения и, если надо, рисует граф.

## start_process_with
* Начинаем обрабатывать решения с указанного uid и повторяем это до указанной глубины рекурсии.

#### Объявление
* `def start_process_with(
        decisionID, depth,
        firstDateForNodes=None, lastDateForNodes=None,
        nodesIndegreeRange=None, nodesOutdegreeRange=None,
        nodesSupertypes=None, nodesTypes=None,
        includeIsolatedNodes=True,
        firstDateFrom=None, lastDateFrom=None, docTypesFrom=None,
        supertypesFrom=None,
        firstDateTo=None, lastDateTo=None, docTypesTo=None,
        supertypesTo=None,
        weightsRange=None,
        graphOutputFilePath=PATH_TO_JSON_GRAPH, showPicture=False,
        takeHeadersFromLocalStorage=False,
        sendRequestToUpdatingHeadersInBaseFromSite=False,
        whichSupertypeUpdateFromSite=None,
        visualizerParameters=(20, 1, (40, 40)))`

#### Параметры
1. decisionID — 
2. depth —
3. firstDateForNodes —
4. lastDateForNodes —
5. nodesIndegreeRange —
6. nodesOutdegreeRange —
7. nodesSupertypes —
8. nodesTypes —
9. includeIsolatedNodes —
10. firstDateFrom —
11. lastDateFrom —
12. docTypesFrom —
13. supertypesFrom —
14. firstDateTo —
15. lastDateTo —
16. docTypesTo —
17. supertypesTo —
18. weightsRange —
19. graphOutputFilePath — по умолчанию PATH_TO_JSON_GRAPH
`PATH_TO_JSON_GRAPH = os.path.join(RESULTS_FOLDER_NAME,JSON_GRAPH_FILENAME)
RESULTS_FOLDER_NAME = 'Results' 
JSON_GRAPH_FILENAME = 'graph.json'`
20. showPicture — показывать ли картинку.
21. takeHeadersFromLocalStorage — взять ли заголовки из локального хранилища.
22. sendRequestToUpdatingHeadersInBaseFromSite — посылать ли запрос на обновление заголовков в базе данных с сайта.
23. whichSupertypeUpdateFromSite — какой супертип обновлять с сайта.
24. visualizerParameters —  параметры для visualizer, по умолчанию (20, 1, (40, 40)).


## get_all_links_from_all_headers
* Получаем все ссылки из всех заголовков.

#### Объявление
* `def get_all_links_from_all_headers(
        sendRequestToUpdatingHeadersInBaseFromSite:Bool,
        whichSupertypeUpdateFromSite:Bool)`

#### Параметры
1. sendRequestToUpdatingHeadersInBaseFromSite — посылаем ли запрос на обновление заголовков с сайта.
2. whichSupertypeUpdateFromSite — обновляем ли супертип с сайта.
#### Возвращает
1. jsonLinks — ссылки на решения.