**Middleware** - это классы-обработчики, которые используются агентом для манипуляции сообщениями на разных этапах обработки пакетов заданий. Класс-обработчик получает в метод **handle** 2 параметра:
* _message_ - объект класса **ServantMessage**.
* _next_ - функция для перехода к следующим обработчикам.

Можно использовать следующие стадии обработки **middleware**:
* _MESSAGE_RECEIVED_STAGE_ - на данной стадии можно производить манипуляции с сообщением от сервера до начала обработки его модулем.
* _MESSAGE_SEND_STAGE_ - на данной стадии можно производить манипуляции с сообщением, которое будет отправлено серверу.

Класс **middleware** должен быть унаследован от **MiddlewareBase**. Метод **handle** должен вызвать функцию **next**, чтобы поступающее сообщение достигло своего назначения. 

## Пример

Ниже представлен пример **middleware**, который добавляет специальное свойство в сообщение для сервера:

```javascript
'use strict';

const core = require('./core');

const MiddlewareBase = core.MiddlewareBase;

class TestMiddleware extends MiddlewareBase {
    constructor(agent) {
        super();

        this._agent = agent;
    }

    get stage() {
        return core.MESSAGE_SEND_STAGE;
    }

    handle(message, next) {
        if (message.data) {
            message.data.dt = Date.now();
        }
        next();
    }
}

module.exports = (agent) => {
    return new TestMiddleware(agent);
};
```