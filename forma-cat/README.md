# Forma + котик 🐱

**Forma** — [wrong-nebula/forma](https://github.com/wrong-nebula/forma) — лёгкий
(~1.7 MB native / ~0.8 MB WASM) pure-Rust 3D-движок для ИИ-агентов:
замена headless Blender (`bpy`) с декларативным языком **Forma-Pipe**,
строгими watertight-проверками и встроенным рендером без GPU.

В этой папке Forma установлена и на ней смоделирован милый рыжий котик.

## Что установлено

| Компонент | Как | Версия / путь |
|---|---|---|
| Forma CLI (WASM) | `npm install forma-3d` в этой папке | `forma 0.4.5` (`npx forma-3d`) |
| MCP-сервер | `npx -y -p forma-3d forma-3d-mcp` | 4 инструмента: `eval`, `inspect`, `tx`, `export` |
| Agent Skill | `.agents/skills/forma/SKILL.md` (из репозитория Forma) | — |

Rust/Cargo в окружении нет, поэтому выбран zero-install npm WASM путь
(см. `docs/agent-setup.md` в репозитории Forma, Path A). Node.js v22.

Проверка:

```sh
cd forma-cat
npx -y forma-3d --version          # forma 0.4.5
npx -y forma-3d spec                # справка по Forma-Pipe
```

MCP-конфиг (для Claude Code / Cursor / Codex и т.п., **не применяется
автоматически** — вставьте вручную в свой клиент):

```json
{
  "mcpServers": {
    "forma": {
      "command": "npx",
      "args": ["-y", "-p", "forma-3d", "forma-3d-mcp"]
    }
  }
}
```

## Котик

![Котик — 4 вида](cat.png)

- **Исходник:** [`cat.forma`](cat.forma) — 35 частей на Forma-Pipe
  (тело, животик, голова, мордочка, нос, рот, глаза с бликами, ушки
  с розовой серединой, полоски на лбу, румянец, усы, передние лапы
  с розовыми подушечками, задние лапы, хвост с тёмным кончиком,
  красный ошейник с золотым колокольчиком).
- **Единицы:** `units("cm")`, котик сидит и смотрит на `-Y`
  (поэтому во `front`-виде видна мордочка). Высота ~37 см в единицах модели.
- **Проверка:** каждая из 35 частей — `WT=ok NM=0 B=0`
  (watertight, 0 non-manifold). Части намеренно пересекаются
  (глаза в голове, животик в теле и т.д.), поэтому `forma lint`
  честно показывает их как `INTERSECTING` в графе контактов — это дизайн, а не ошибка.

### Файлы

| Файл | Что это |
|---|---|
| `cat.forma` | исходный скрипт Forma-Pipe |
| `cat.glb` | 3D-модель (glTF, PBR-материалы) — открыть в Blender / онлайн-вьюере |
| `cat.png` | рендер в 4 видах (front / right / top / iso), без GPU |
| `cat_front.png` / `cat_iso.png` | рендеры с одного вида |
| `cat.svg` | технический чертёж с размерами (`forma draw`) |
| `cat.stl` / `cat.obj` / `cat.3mf` | экспорт для 3D-печати и других программ |

### Как пересобрать

```sh
cd forma-cat
npx -y forma-3d eval --strict --scene \
  --out cat.glb --render cat.png --draw cat.svg cat.forma
```

Другие форматы — просто поменяйте `--out cat.stl` / `cat.obj` / `cat.3mf`,
вид рендера — `--view front|back|right|left|top|iso`.

### Как это устроено (кусок `cat.forma`)

```forma
units("cm")
body   = sphere(11) | scale(1, 0.95, 1.15) | subsurf(levels=1) | move(0, 0, 12) | mat("orange", color=(1.0, 0.55, 0.2), roughness=0.9)
head   = sphere(8.5) | subsurf(levels=1) | move(0, -5, 26) | mat("orange", color=(1.0, 0.55, 0.2), roughness=0.9)
ear_l  = cone(4.5, 0, 7) | rot(0, -18, 0) | move(-5.5, -4, 33) | mat("orange", ...)
tail   = tube([(-8, 6, 3), (-11, 2, 4), (-12, -3, 6), (-10, -7, 9)], r=1.8) | mat("orange", ...)
collar = torus(7.5, 1.0) | move(0, -2, 19) | mat("red", color=(0.9, 0.2, 0.25), ...)
```

Нюансы, которые выяснилось по ходу:

- `rot(...)` нужно ставить **до** `move(...)`, иначе поворот будет вокруг начала координат.
- Мелкие детали (глаза, полоски, подушечки) надо ставить так, чтобы они
  реально выступали за поверхность большой сферы, а не были полностью внутри неё.
- `subsurf(levels=1)` на теле/животе/голове сглаживает границу пересечения
  кремового животика с оранжевым телом.

## Дальше

- Документация Forma: <https://github.com/wrong-nebula/forma> (`docs/`, `SKILL.md`, `llms.txt`)
- Язык: `npx -y forma-3d spec` и `npx -y forma-3d spec --topic deform|curves|uv|remesh|scene`
