# Event Eidos

**Computational Ontology for Event Storming**

Этот проект является исследованием семантической структуры понятия `Domain Event` в методологии Event Storming.

## Концепция

Мы исходим из гипотезы, что смысл События (Event) определяется контекстом (Bounded Context), в котором оно рассматривается.
Векторизуя структуру связей (RDF Graph) из всех контекстов, мы вычисляем **Эйдос** — инвариантное семантическое ядро события.

## Структура репозитория

* `ontology/domain-event.ttl` — Формализованная суб-онтология Event Storming (Turtle syntax, Version 2.0).
* `docs/ontology-spec.md` — Спецификация и описание семантических полей.
* `notebooks/` — Jupyter Notebook с расчетом векторов и визуализацией.

## Технологический стек

* Python 3.12+
* uv (Package Manager)
* RDFLib (Graph Parsing)
* Sentence Transformers** (Embeddings)
