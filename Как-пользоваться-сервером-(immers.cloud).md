## Общие положения и советы

- для использование терминала лучше всего использовать `tmux`. Tmux держит вашу сессию в демоне - то есть даже если ssh подключение потеряется вы все равно не потеряете прогресс.
  - `tmux new -s <имя сессии>` - для создания новой сессии
  - `tmux attach -s <имя сессии>` - для подключения к существующей сесии
  - `man tmux` - справка
  - https://habr.com/ru/post/327630/ - шпоргалка по tmux на хабре
- список утилит предустановленных на сервере
  - htop - позволяет мониторить ресурсы сервера
  - nvtop - позволяет посмотреть какие gpu сейчас загружены, а также оценить утилизацию гпу
  - vim - текстовый редактор
  - mc - файловый менеджер
  - conda - менеджер пакетов python
- Все данные хранятся в `/data` дериктории
  - дериктория доступна только на чтение
  - не надо копировать данные отуда в свою домашнюю директорию и забивать диск - иначе забаним :-)
  - если вам нужно как то изме5нить данные или загрузить новые пишите админам
    - gosha20777
    - ei-grad

```
LADD_V4_spring.zip  LADD_V4_winter.zip           full       sdd-lacmus-version  summer
LADD_V4_summer.zip  cloud-mail-ru-downloader.sh  readme.md  spring              winter
```

`Примечание 1:` Перед тем как начать обучать модель убедитесь какие из gpu заняты, а какие свободны. Это можно проверить командой `nvtop`

`Примечание 2:` Мониторьте ресурсы во время обучения! (tmux + screen split + htop + nvtop):

```
$ tmux new -s monitop-session
(in tmux) [ctrl+b]+[shft+'] # split

htop
───────────────────────────────────────────────────────────────────────
nvtop                                     
[monitop-session] 0:bash*                  "jupyterhub" 14:33 11-Feb-20
```

`Примечание 3:` Следите за памятью GPU. Если ваша сетка увала или завершила работу некорректно то память gpu не всегда может быть очизена. в таком сучае нудно убить процесс ручками по PID `kill -SIGKILL PID`

`Примечание 3:` Изучайте Linux и bash. Полезный навык в жизни :-)

## Установка и настройка окружения (tf+keras+lacmus)

```bash
cd # go to home dir 
mkdir projects && cd projects
git clone https://github.com/lacmus-foundation/lacmus.git
cd lacmus
conda create -n lacmusenv python=3.7 anaconda
source activate lacmusenv
(lacmusenv) conda install tensorflow-gpu==1.14
(lacmusenv) pip install numpy --user
(lacmusenv) pip install . --user
(lacmusenv) python setup.py build_ext --inplace
```

## Обучение модели

- сарайтесь эффективно испозьзовать GPU (забивать их на 100%)
- будет лучше, если вы как то отметите в слак канале что вы заняли такой-то ГПУ
- Обучать момжно только модели связаные с lacmus. Если вы будете тренить что то свое - бан :-) Для этих целей вы можете обратиться к [DTL](https://immers.cloud/) и купить у них. Они крутые ребята. 
- Следите за утилизацией!

Изучите ман:
```
keras_retinanet/bin/train.py -h
```

Пример запуска:

```bash
keras_retinanet/bin/train.py \
  --backbone mobilenet224_1.0 \
  --weights snapshots/mobilenet224_1.0_csv_01.h5 \
  --config config.ini \
  --gpu 0 \
  --multiprocessing \
  --workers 6 \
  --max-queue-size 10 \
  --batch-size 6 \
  --val-annotations /data/sdd-lacmus-version/val_annotations_pedestrian.csv \
  csv /data/sdd-lacmus-version/train_annotations_pedestrian.csv labels.csv
```

Обатите внимания на флаги
```
--gpu 0
--multiprocessing
--workers 6
--max-queue-size 10
--batch-size 6
```