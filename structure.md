### Folder structure
MagiChat/
├─ bot/                   # Основной код бота
│   ├─ bot.js             # Точка входа, обработка команд и событий
│   ├─ commands/          # Команды бота
│   │   ├─ cast.js         # Использование заклинаний
│   │   ├─ roll.js         # Бросок кубика
│   │   ├─ inventory.js    # Управление инвентарем
│   │   └─ character.js    # Редактор персонажа
│   ├─ events/            # События (дождь, трансформации и т.д.)
│   │   ├─ weather.js
│   │   ├─ transform.js
│   │   └─ misc.js
│   ├─ utils/             # Вспомогательные функции
│   │   ├─ db.js           # Работа с базой
│   │   ├─ dice.js         # Генератор кубиков
│   │   └─ stickers.js     # Связь с стикерами
│   └─ config.js          # Настройки бота, токен, ID админов
│
├─ data/                  # Данные игры
│   ├─ characters.json     # Характеристики персонажей
│   ├─ items.json          # Инвентарь и предметы
│   ├─ spells.json         # Заклинания
│   └─ events.json         # Сценарные события
│
├─ img/                   # Картинки и иконки
│   ├─ spells/            # Иконки заклинаний
│   ├─ items/             # Картинки предметов
│   └─ stickers/          # Стикеры, которые бот распознаёт
│
├─ ref/                   # Референсы, шаблоны, PDF, заметки DnD
│   ├─ dnd_manuals/
│   ├─ maps/
│   └─ lore/
│
├─ web/                   # HTML5 интерфейс (будущее)
│   ├─ index.html
│   ├─ css/
│   └─ js/
│
├─ package.json           # Зависимости проекта (node)
├─ package-lock.json
└─ README.md
