# Публикация на GitHub

Репозиторий уже подготовлен локально: `C:\Users\dgd19\Desktop\прог\github\prompt-pack-template`.

## 1. Создать репозиторий

```bash
cd C:\Users\dgd19\Desktop\прог\github\prompt-pack-template
git init
git add .
git commit -m "Prompt pack template v1"
gh auth login
gh repo create prompt-pack-template --public --source=. --push
```

Без `gh`: создайте пустой репозиторий на github.com и выполните

```bash
git remote add origin https://github.com/<user>/prompt-pack-template.git
git branch -M main
git push -u origin main
```

## 2. Оформить карточку

Description (EN):
`Structured prompt template + JSON schema for TikTok/Reels ad creatives: hooks, scripts, RU+EN prompts.`

Topics:
`prompt-engineering`, `ai`, `tiktok`, `reels`, `advertising`, `llm`, `json-schema`, `creative`, `marketing`

## 3. Что даёт трафик

- README с шаблоном и примером — его индексирует GitHub Search;
- ссылка на бота в README (семь дней, 500★);
- добавить репозиторий в awesome-списки: `awesome-chatgpt-prompts`, `awesome-ai-tools` (через PR, по правилам списка);
- в каждом релизе — changelog шаблона, чтобы репозиторий выглядел живым;
- Discussions включить и отвечать на вопросы по структуре промптов.

## 4. Метка для учёта

Ссылка на бота: `https://t.me/prostoBrut_bot?start=github`
Бот пишет метку в таблицу `starts`, по ней видно переходы и оплаты с GitHub.

## 5. Правила

- не спамить ссылкой в issues чужих репозиториев;
- в PR в awesome-списки — только если формат списка допускает инструменты;
- не выдавать шаблон за open-source приложение: код приложения закрыт, шаблон — MIT.
