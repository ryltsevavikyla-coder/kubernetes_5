# Домашнее задание к занятию «Helm»

## Задание 1

### Чарт
- [myapp/](https://github.com/ryltsevavikyla-coder/kubernetes_5/tree/main/myapp)
- [values.yaml](https://github.com/ryltsevavikyla-coder/kubernetes_5/blob/main/values.yaml)



### Скриншоты

**Структура чарта:**

![chart-structure](https://github.com/ryltsevavikyla-coder/kubernetes_5/blob/main/Screenshot%202026-12-01%20135323.png?raw=true)

**Установка первой версии:**

![install-myapp1](https://github.com/ryltsevavikyla-coder/kubernetes_5/blob/main/Screenshot%202026-12-01%20135701.png?raw=true)

**Под запущен:**

![pod-myapp1](https://github.com/ryltsevavikyla-coder/kubernetes_5/blob/main/Screenshot%202026-12-01%20135714.png?raw=true)

---

## Задание 2


Запущены три экземпляра приложения:
- `myapp1` (тег 1.25) в namespace `app1`
- `myapp2` (тег 1.26) в namespace `app1`
- `myapp3` (тег 1.27) в namespace `app2`

### Скриншоты

**Список релизов Helm:**

![helm-list](https://github.com/ryltsevavikyla-coder/kubernetes_5/blob/main/Screenshot%202026-12-01%20140525.png?raw=true)

**Поды в namespace app1 и app2:**

![pods-namespaces](https://github.com/ryltsevavikyla-coder/kubernetes_5/blob/main/Screenshot%202026-12-01%20140510.png?raw=true)

**Дополнительно (все ресурсы):**

![all-resources](https://github.com/ryltsevavikyla-coder/kubernetes_5/blob/main/Screenshot%202026-12-01%20135942.png?raw=true)

