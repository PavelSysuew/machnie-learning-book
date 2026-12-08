# Машинное обучение с PyTorch и Scikit-Learn

Учебный репозиторий с практикой по книге «Машинное обучение с PyTorch и Scikit-Learn» Себастьяна Рашки, Юси (Хэйдена) Лю и Вахида Мирджалили. [Книга на сайте издательства](https://bhv.ru/product/mashinnoe-obuchenie-s-pytorch-i-scikit-learn/)

## Персептрон

- [`perseptron.py`](perseptron.py) — реализация бинарного классификатора на NumPy.
- [`perseptron.ipynb`](perseptron.ipynb) — реализация персептрона в Jupyter Notebook.

## Запуск

Из корня репозитория в Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy jupyterlab
python -m jupyterlab perseptron.ipynb
```
