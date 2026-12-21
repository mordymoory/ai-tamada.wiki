Свой REST API для сценариев проект **не публикует**. Пользователь работает через Streamlit или командную строку. GigaChat используется как внешний API анализа описания.

| Назначение | Точка вызова |
| --- | --- |
| Сайт | `python -m streamlit run main.py` |
| План в консоли | `python main.py --event examples/test_event_1.txt` |
| Режим ведущего | Консольная команда с `--host` |
| Диагностика поиска | `python main.py knowledge --help` |
| Анализ описания в Python | `analyze_event()` в [event_analysis.py](https://github.com/mordymoory/ai-tamada/blob/main/event_analysis.py) |
| Сборка в Python | `build_scenario()` в [scenario_preview.py](https://github.com/mordymoory/ai-tamada/blob/main/scenario_preview.py) |

[← Все разделы](https://github.com/mordymoory/ai-tamada/wiki)