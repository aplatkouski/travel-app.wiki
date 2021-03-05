## Пререквезит:
* @Helias подготавливает прототип главной страницы
* @aplatkouski базовую конфигурацию проекта и открывает PR

## Зафиксированные соглашения
* Структуру приложения см. в [статье](https://jaysoo.ca/2016/02/28/organizing-redux-application/)
* Для работы со списком классов (className) использовать пакет ``clsx``
* не окончательно: team-leader: @aplatkouski
* Третий язык приложения: Немецкий
* Картинки и видео необходимо предварительно залить на сторонний хостинг
  * Back-end будет отдавать url вместо файлов
* back-end и front-end будут расположены в разных репозиториях
* не окончательно: ``WithStyles`` из material-ui пакета предпочтительней вместо styled-component
* Для сохранения сессии пользователя между перезагрузками страницы будет использоваться token
* для реализации CI будет использован heroku
* рейтинг - это свойство достопримечательности (не страны)
* разработка ведётся по GitHub flow - используется линейная структура (git merge --ff)
  * для мержа своих PR используйте "Reabase and merge"
  * данные скачиваются только командой ``git pull --rebase`` или ``git fetch && git rebase``
* репозиторий для backend и конфигурация heroku @natallia-js реализует совместно с @aplatkouski


## Stage 1 - Mart 7
* @AnnaD - Header
* @Helias - Search field
* @aplatkouski - Country card + Footer
* @natallia-js - Описывает interface всех объектов проекта: Country, User, Sights
