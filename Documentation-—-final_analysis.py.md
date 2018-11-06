## get_clean_links()
* Получение обработанных ссылок
#### Объявление
* `def get_clean_links(collectedLinks: dict, courtSiteContent: dict)`
#### Параметры
1. collectedLinks: dict - словарь с черновыми ссылками как значение и uid документа как ключ
2. courtSiteContent: dict  - словарь словарей,  `{'date': 'date_str', 'title': 'title_str', 'url': 'link_str'}` и ключ: uid документа
#### Возвращает
1. checkedLinks - словарь обработанных ссылок
2. rejectedLinks - словарь отклоненных ссылок


## get_link_graph()
* Получение графа по обработанным ссылкам
#### Объявление
* `def get_link_graph(checkedLinks)`
#### Параметры
1. checkedLinks - словарь подходящих ссылок, ключ: uid документа, значение: словарь из обработанных ссылок
#### Возвращает
1. tuple (vertices = [], edges = [(citing_decision_id, cited_decision_id, weight), (),...])


## 
* 

#### Объявление
* ``

#### Параметры
1.
#### Возвращает
1.