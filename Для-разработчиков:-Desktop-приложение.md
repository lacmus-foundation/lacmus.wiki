# Desktop приложение проекта Lacmus

## Введение

Клиентская часть lacmus состоит из 2 модулей:

-  UI клиент - кросс платформенное `dotnet core` приложение построенное с использованием [avalonia UI](https://avaloniaui.net/) и [reactive UI](https://reactiveui.net/).
- Локальный сервер - представляет собой `docker` образ с небольшим `python` rest-api веб сервисом на `flask`. Данный сервер производит обработку изображений с помощью нейронной сети и отдает клиенту ответ о результатах работы нейронной сети. Данный сервер поднимается локально в docker контейнере.

**Общая архитектурная схема**

![](imgs/Desktop-app-main-architecture.jpg)

Оригинальная схема доступна по [ссылке](https://miro.com/welcomeonboard/l05NVrvCIC5jak2ejErTKvxOawef8bb9EaAU3LAkZKSyrjSob9kiaqB62Lr5uQcV).

## Desktop UI client

Клиент отображает пользовательский интерфейс, осуществляет управление всеми другими компонентами программы c внешними модулями (docker-ml-server). Клиент построен на MVVM паттерне и имеет 3 компоненты: Model, View, ViewModel.

Весь исходный код клиента находится в директории `/RescuerLaApp`. Основная ветка разработки - `dev_desktopApp`.

https://github.com/lizaalert/lacmus/tree/dev_desktopApp/RescuerLaApp

#### Полезные ссылки

*Подробнее о MVVM паттерне можно почитать тут*

- https://habr.com/ru/post/338518/ - MVVM часть 1
- https://habr.com/ru/post/339538/ - MVVM часть 2
- https://habr.com/ru/post/445098/ - reactiveUI - DynamicData
- https://habr.com/ru/post/303650/ - reactiveUI - часть 1
- https://habr.com/ru/post/303898/ - reactiveUI - часть 2
- https://habr.com/ru/post/305350/ - reactiveUI - часть 3

*Другие ссылки*

- https://github.com/AvaloniaUI/Avalonia - официальный репозиторий
- https://avaloniaui.net/docs/ - официальная документация avalonia UI
- https://reactiveui.net/docs/ - официальная документация reactiveUI
- https://docs.microsoft.com/ru-ru/dotnet/framework/wpf/ - официальная документация WPF

*Интересные проекты (можно смотреть как примеры)* 

- http://wieslawsoltes.github.io/Core2D/
- https://github.com/zkSNACKs/WalletWasabi
- https://github.com/VitalElement/AvalonStudio
- https://github.com/RolandPheasant/DynamicData.Snippets - примеры ReactiveUI
- https://github.com/CreateLab/MessageBox.Avalonia

### View

View представлена `XAML` кодом с описанием интерфейса:
https://github.com/lizaalert/lacmus/tree/dev_desktopApp/RescuerLaApp/Views

- `MainWindow.xaml` - основное окно программы

![](imgs/Desktop-app-ui.png)

Интерфейс состоит из следующих блоков. Также приведены используемые контролы и ссылки на avalonia UI документацию, ссылки на соответствующие строки кода:

- [Главное меню программы](https://github.com/lizaalert/lacmus/blob/dev_desktopApp/RescuerLaApp/Views/MainWindow.xaml#L22)
  - [StackPanel](https://avaloniaui.net/docs/controls/stackpanel)
  - [Grid](https://avaloniaui.net/docs/controls/grid)
  - [Menu](https://avaloniaui.net/docs/controls/menu)
- [Туллбар](https://github.com/lizaalert/lacmus/blob/dev_desktopApp/RescuerLaApp/Views/MainWindow.xaml#L55)
  - [StackPanel](https://avaloniaui.net/docs/controls/stackpanel)
  - [Grid](https://avaloniaui.net/docs/controls/grid)
  - [ToolTip](https://avaloniaui.net/docs/controls/tooltip)
  - [Button](https://avaloniaui.net/docs/controls/button)
- [Окно просмотра фотографий (ViewPort)](https://github.com/lizaalert/lacmus/blob/dev_desktopApp/RescuerLaApp/Views/MainWindow.xaml#L150)
  - [Grid](https://avaloniaui.net/docs/controls/grid)
  - [ScrollViewer](https://avaloniaui.net/docs/controls/scrollviewer)
  - [paz:ZoomBorder](https://github.com/wieslawsoltes/PanAndZoom) - кастомный контрол
  - [Canvas](https://avaloniaui.net/docs/controls/canvas)
  - [ContextMenu](https://avaloniaui.net/docs/controls/contextmenu)
  - [Polygon](https://docs.microsoft.com/ru-ru/dotnet/framework/wpf/graphics-multimedia/how-to-draw-a-closed-shape-by-using-the-polygon-element) - ссылка на MSDN
- [Карусель фотографий (Боковая панель со списком фотографий и их миниатюрами)](https://github.com/lizaalert/lacmus/blob/dev_desktopApp/RescuerLaApp/Views/MainWindow.xaml#L84)
  - [Grid](https://avaloniaui.net/docs/controls/grid)
  - [ListBox](https://avaloniaui.net/docs/controls/listbox)
  - [Canvas]()
  - [StackPanel](https://avaloniaui.net/docs/controls/stackpanel)
  - [CheckBox]()
- [Строка состояния](https://github.com/lizaalert/lacmus/blob/dev_desktopApp/RescuerLaApp/Views/MainWindow.xaml#L197)
  - [Grid](https://avaloniaui.net/docs/controls/grid)
  - [TextBlock](https://avaloniaui.net/docs/controls/textblock)

#### Полезные ссылки

- https://github.com/AvaloniaUI/Avalonia - официальный репозиторий
- https://avaloniaui.net/docs/ - официальная документация avalonia UI
- https://docs.microsoft.com/ru-ru/dotnet/framework/wpf/ - официальная документация WPF

### View-Model

View-Model представлена `cs` кодом.  View-Model спроектирована с использованием ReactiveUI фреймворка, вместо стандартного `INotifyPrepertyChange` интерфейса:
https://github.com/lizaalert/lacmus/tree/dev_desktopApp/RescuerLaApp/ViewModels

- `MainWindowViewModel.cs` - главная VM программы

#### Полезные ссылки

- https://github.com/AvaloniaUI/Avalonia - официальный репозиторий
- https://avaloniaui.net/docs/ - официальная документация avalonia UI
- https://reactiveui.net/docs/ - официальная документация reactiveUI

### Model

Model представлена `cs` кодом:
https://github.com/lizaalert/lacmus/tree/dev_desktopApp/RescuerLaApp/Models

- `Docker.cs` - Docker агент - осуществляет управление Docker контейнерами.

#### Полезные ссылки

- https://github.com/AvaloniaUI/Avalonia - официальный репозиторий
- https://avaloniaui.net/docs/ - официальная документация avalonia UI
- https://reactiveui.net/docs/ - официальная документация reactiveUI

## Local ML Server

Сервер представляет собой `docker` образ с небольшим `python` rest-api веб сервисом на `flask`. Сервер разворачивается в docker контейнере и слушает `5000` порт.

Исходный код доступен в файле `inference.py`:

- https://github.com/lizaalert/lacmus/blob/master/RetinaNet/inference.py

Официальный docker repository доступен тут:

- https://hub.docker.com/repository/docker/gosha20777/test

### Описание Rest API

Сервер использует один POST запрос

`/image`

```jso
REQUEST
{
	"data": image byte array (base64)
}

RESPONSE
{
	"objects"[
		{
			"score": string, (float)
			"xmin": string,  (int)
			"ymin": string,  (int)
			"xmax": string,  (int)
			"ymax": string,  (int)
		},
		...
	]
}
```
