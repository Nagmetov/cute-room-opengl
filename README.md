# Cute Room — 3D Scene Renderer (OpenGL)

Мини-движок на C++/OpenGL для загрузки и отрисовки 3D-сцены с управлением камерой от первого лица. Курсовая работа по компьютерной графике (БГТУ).

## Возможности

- Загрузка `.obj`-моделей через **Assimp** (рекурсивный обход узлов сцены, разбор мешей и материалов)
- Компиляция и линковка **GLSL**-шейдеров с проверкой ошибок
- FPS-камера: перемещение (WASD) и обзор мышью (yaw/pitch с ограничением по вертикали)
- Загрузка текстур через **stb_image**
- Рендеринг через **GLEW** + **GLFW**, матрицы через **GLM**

## Зависимости

- [GLFW](https://www.glfw.org/) — окно и ввод
- [GLEW](http://glew.sourceforge.net/) — загрузка функций OpenGL
- [GLM](https://github.com/g-truc/glm) — математика (векторы/матрицы)
- [Assimp](https://github.com/assimp/assimp) — импорт 3D-моделей
- [stb_image](https://github.com/nothings/stb) — загрузка текстур (header-only)

Проще всего поставить через [vcpkg](https://vcpkg.io/):

```bash
vcpkg install glfw3 glew glm assimp stb
```

## Сборка

```bash
g++ src/main.cpp -o cute_room -lglfw -lGLEW -lGL -lassimp
```

(На Windows — через Visual Studio с подключёнными выше библиотеками через vcpkg/NuGet.)

## Запуск

Положите свою `.obj`-модель рядом с исполняемым файлом под именем `model.obj` (или поменяйте путь в `loadModel(...)` в `src/main.cpp`) и запустите:

```bash
./cute_room
```

Управление: **W/A/S/D** — перемещение, **мышь** — обзор.

> Оригинальная сцена курсовой работы (декоративная 3D-комната с мебелью) не включена в репозиторий — задействуйте любую совместимую `.obj`-модель.

## Лицензия

MIT
