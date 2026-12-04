---
id: "<% tp.system.prompt("Введите ID требования", "REQ-XXX-YYY") %>"
title: "<% tp.system.prompt("Введите краткое название требования") %>"
level: "<% await tp.system.suggester(["Система", "Аппарат", "Подсистема", "Компонент подсистемы"], ["Система", "Аппарат", "Подсистема", "Компонент подсистемы"]) %>"
type: "<% await tp.system.suggester(["Функциональное", "Нефункциональное", "Бизнес-требование", "Ограничение"], ["Функциональное", "Нефункциональное", "Бизнес-требование", "Ограничение"]) %>"
priority: "<% await tp.system.suggester(["Высокий", "Средний", "Низкий"], ["high", "medium", "low"]) %>"
status: "<% await tp.system.suggester(["Черновик", "Утверждено", "Реализовано", "Отклонено"], ["draft", "review", "approved", "implemented", "rejected"]) %>"
created: <% tp.date.now("YYYY-MM-DD") %>
tags: [req, <% tp.system.prompt("Объект") %>]
---

# <% tp.frontmatter.title %>

**ID:** `<% tp.frontmatter.id %>`  
**Уровень:** `<% tp.frontmatter.level %>`  
**Тип:** `<% tp.frontmatter.type %>`  
**Приоритет:** `<% tp.frontmatter.priority %>`  
**Статус:** `<% tp.frontmatter.status %>`  
**Дата создания:** `<% tp.frontmatter.created %>`

## Описание
<% tp.system.prompt("Опишите требование (можно использовать Markdown)", "", true) %>
## Связанные требования
- 
## Комментарии
- 