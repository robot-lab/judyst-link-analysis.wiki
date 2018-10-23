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
* `def get_rude_links_for_multiple_docs(headers: JSON)`
#### Параметры 
1. headers - заголовки документов
#### Возвращает
1. rudeLinks - словарь черновых ссылок