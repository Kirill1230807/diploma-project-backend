## 2.1. Контекстне та контейнерне моделювання системи (C4 Model)

### 2.1.1. Діаграма системного контексту (C4 Level 1 — System Context)

Діаграма системного контексту визначає зовнішні межі корпоративного месенджера **Pingu**, ключові ролі користувачів та інтеграцію із зовнішніми програмними платформами відповідно до розділу [System Context](./srs.md#1-system-context-контекст-системи).

```mermaid
C4Context
    title System Context Diagram (Level 1) — Pingu Corporate Messenger

    Person(employee, "Співробітник (Employee)", "Авторизований користувач Android-клієнта, який здійснює E2EE-комунікацію в чатах і каналах")
    Person(admin, "Адміністратор організації (Workspace Admin)", "Привілейований користувач, який керує робочими просторами, ролями RBAC, сесіями та аудитом")

    System(pingu, "Pingu Corporate Messenger", "Розподілена клієнт-серверна система корпоративної комунікації із наскрізним шифруванням (Signal Protocol) та архітектурою Zero-Knowledge Server")

    System_Ext(fcm, "Firebase Cloud Messaging (FCM)", "Зовнішній хмарний сервіс Google для доставки службових сигнальних сповіщень (Silent Push) на Android-пристрої")

    Rel(employee, pingu, "Обмінюється E2EE-повідомленнями, публікує та отримує криптографічні бандли Prekeys", "HTTPS / REST (JSON), WSS / STOMP")
    Rel(admin, pingu, "Керує каналами, призначає ролі RBAC, анулює сесії, переглядає журнал аудиту", "HTTPS / REST (JSON)")
    Rel(pingu, fcm, "Надсилає зашифровані службові сигнали про наявність нових пакетів для офлайн-клієнтів", "HTTPS / FCM HTTP v1 API")