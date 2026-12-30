# smart-wl — охотник за VLESS-ключами под белые списки РФ

Автообновляемая сборка умного Xray-профиля с автовыбором самого быстрого узла
(`observatory` + балансировщик `leastPing`) для импорта в Happ.

## Готовые ссылки

- **Xray JSON-профиль (Happ):**
  `https://raw.githubusercontent.com/victorovichslav-prog/tirk/main/smart-neton.json`
- **Запасная Base64-подписка (20 живых `vless://`):**
  `https://raw.githubusercontent.com/victorovichslav-prog/tirk/main/sub-wl.txt`

## Как это работает

`build_smart_json.py` (только стандартная библиотека Python):

1. Через GitHub API находит `.txt`-файлы в `igareck/vpn-configs-for-russia`
   (приоритет файлам с `white`, `cidr`, `sni`, `wl`) и в `zieng2/wl` (все `.txt`).
2. Декодирует обычный текст и Base64-подписки, извлекает все `vless://`-ссылки.
3. Парсит `reality`/`tls`, транспорты `tcp`(raw), `ws`, `grpc`, `httpupgrade`,
   `flow`, `encryption`; битые ссылки отбрасывает.
4. Дедуплицирует узлы по `host:port`, берёт до 300 кандидатов, многопоточно
   проверяет TCP-доступность (timeout 2.5 с) и сортирует по задержке.
5. Отбирает до 20 живых узлов с уникальными хостами и пишет:
   - `smart-neton.json` — Xray-конфиг: inbound'ы socks `10808` / http `10809`
     со sniffing, outbounds `proxy-0`…`proxy-19` + `direct` + `block`,
     `observatory` (пробы `generate_204` каждые 30 с) и `routing` с балансером
     `auto-balancer` (`leastPing`, fallback `proxy-0`); локальные подсети идут
     напрямую (`direct`), остальной TCP/UDP — через балансер;
   - `sub-wl.txt` — Base64-подписка из тех же 20 живых ссылок.

## Автообновление

GitHub Actions workflow `.github/workflows/hunt.yml` запускается каждые 30 минут
(`cron: '*/30 * * * *'`) и вручную (`workflow_dispatch`), пересобирает конфиг и
коммитит изменения `smart-neton.json` и `sub-wl.txt`.

## Локальный запуск

```bash
python build_smart_json.py
```