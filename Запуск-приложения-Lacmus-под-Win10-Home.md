Приложение Lacmus проще запускается и лучше работает на Linux или Win10 Pro, но под Win10 Home его также можно запустить. Ниже инструкция как запустить приложение под Win 10 Home.
### 1. Скачать и установить аналог Docker для Win10Home.
Инструкцию можно найти тут:
[Docker. Запуск Docker на Windows без Hyper-v](https://pacificsky.ru/virtualization/docker/111-docker-zapusk-docker-na-windows-bez-hyper-v.html)

Перед установкой нужно проверить включена ли виртуализация на компьютере:

Диспетчер задач-Производительность, в пункте "Виртуализация" должно стоять "Включено".

Если виртуализация выключена, то ее надо включить в настройках BIOS. Описание как это сделать есть, например, тут:
[Как включить аппаратную виртуализацию на ПК](https://support.bluestacks.com/hc/ru/articles/115003174386-%D0%9A%D0%B0%D0%BA-%D0%B2%D0%BA%D0%BB%D1%8E%D1%87%D0%B8%D1%82%D1%8C-%D0%B0%D0%BF%D0%BF%D0%B0%D1%80%D0%B0%D1%82%D0%BD%D1%83%D1%8E-%D0%B2%D0%B8%D1%80%D1%82%D1%83%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8E-VT-%D0%BD%D0%B0-%D0%9F%D0%9A-#%E2%80%9C3%E2%80%9D)
### 2.	Запустить Docker Quickstart Terminal и настроить виртуальную машину.
Зайти в Docker Quickstart Terminal.
Появится IP виртуальной машины, на которой работает докер.

Зайти в Oracle VM VirtualBox. 
Выбрать машину default -> Настроить->Сеть->Дополнительно->Проброс портов.
Создать новое правило проброса портов:
![проброс портов](https://user-images.githubusercontent.com/59261864/74104913-7e8ce180-4b6a-11ea-9179-b53c25567b67.png)
### 3.	В Docker Quickstart Terminal загрузить образ и создать контейнер
В командной строке Docker Quickstart Terminal написать:

docker create -p 5000:5000 --name lacmus_server gosha20777/test:1.3

Начнется загрузка образа с https://hub.docker.com/u/gosha20777

После загрузки образа запустить контейнер:
  docker start lacmus-server 

Проверить что контейнер запущен можно командой:
  docker ps

Если все настройки сделаны верно, то написав в браузере localhost:5000 должна появится надпись: 
  {"status":"server is running"}
### 4.	Далее скачиваем последнюю версию программы с github:
[https://github.com/lacmus-foundation/lacmus/releases](https://github.com/lacmus-foundation/lacmus/releases)
архив win10.rar

Разархивируем папку и двойным щелчком запускаем RescuerLaApp.exe.





