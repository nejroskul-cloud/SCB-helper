
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Помощник СЦБ & ДСП</title>
    <style>
        :root { --ktj-blue: #003366; }
        body { font-family: 'Segoe UI', Arial, sans-serif; background: #f4f7f9; margin: 0; padding: 0; color: #333; }
        header { background: var(--ktj-blue); color: white; padding: 20px; text-align: center; box-shadow: 0 2px 10px rgba(0,0,0,0.2); }
        .safety-alert { background: #ffcc00; color: black; padding: 12px; font-weight: bold; text-align: center; font-size: 14px; border-bottom: 2px solid #e6b800; }
        .container { padding: 15px; max-width: 600px; margin: 0 auto; }
        .card { background: white; border-radius: 12px; padding: 18px; margin-bottom: 15px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); border-left: 5px solid var(--ktj-blue); }
        h2 { color: var(--ktj-blue); font-size: 18px; margin-top: 0; border-bottom: 1px solid #eee; padding-bottom: 8px; }
        p { line-height: 1.5; font-size: 15px; }
        ul { padding-left: 20px; margin: 10px 0; }
        li { margin-bottom: 8px; }
        .footer { text-align: center; padding: 20px; color: #888; font-size: 12px; }
        .btn-forum { display: block; width: 100%; padding: 15px; background: #28a745; color: white; border: none; border-radius: 8px; font-size: 16px; font-weight: bold; text-align: center; cursor: pointer; text-decoration: none; }
    </style>
</head>
<body>

<header>
    <h1 style="margin:0; font-size: 22px;">КТЖ: СЦБ & ДСП</h1>
    <p style="margin:5px 0 0; opacity: 0.8;">Рабочий справочник станционного работника</p>
</header>

<div class="safety-alert">
    ⚠️ БЕЗОПАСНОСТЬ: Хождение по путям только по установленным маршрутам!
</div>

<div class="container">
    <div class="card">
        <h2>🚨 Ложная занятость перегона</h2>
        <p>Порядок действий для ДСП:</p>
        <ul>
            <li>Прекратить отправление поездов на перегон.</li>
            <li>Проверить фактическую свободность через ДНЦ и машинистов.</li>
            <li>Сделать запись в журнале <b>ДУ-46</b>.</li>
            <li>Вызвать работников ШЧ и ПД для осмотра.</li>
            <li>Переход на телефонную связь только по приказу ДНЦ.</li>
        </ul>
    </div>

    <div class="card">
        <h2>🔧 Нормы СЦБ (Стрелки)</h2>
        <p>Технические параметры содержания:</p>
        <ul>
            <li><b>Зазор (отжим):</b> Норма 2-4 мм.</li>
            <li><b>Контроль:</b> При закладке 4 мм контроля быть не должно.</li>
            <li><b>Цвет формы:</b> Темно-синий (официальный).</li>
        </ul>
    </div>

    <div class="card" style="border-left-color: #28a745;">
        <h2>💬 Форум и Обсуждение</h2>
        <p>Здесь вы можете делиться проблемами и находить решения вместе с коллегами со всего Казахстана.</p>
        <button class="btn-forum" onclick="alert('Форум находится в разработке. Скоро здесь будет чат!')">ОТКРЫТЬ ЧАТ</button>
    </div>

    <div class="footer">
        Разработано для железнодорожников Казахстана<br>
        2026 г.
    </div>
</div>

</body>
</html>
