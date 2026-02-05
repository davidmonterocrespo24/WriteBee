# Руководство для разработчиков WriteBee

## 🇷🇺 Русские комментарии к коду

### 📁 Структура проекта

```
writebee/
├── manifest.json          # Конфигурация расширения
├── background.js         # Фоновый сервисный воркер
├── content.js           # Основной контент-скрипт
├── side_panel.html      # HTML боковой панели
├── side_panel.js        # Логика боковой панели (основной файл)
├── styles.css           # Стили всего расширения
├── modules/             # Модули функциональности
│   ├── ai.js           # Основной AI-модуль
│   ├── ragEngine.js    # RAG движок
│   └── ...             # Другие модули
```

### 🔤 Перевод испанских комментариев

#### Основные файлы:

**`side_panel.js`** (основная боковая панель):
```javascript
// Испанский комментарий:
/**
 * Side Panel principal de WriteBee
 * Gestiona el chat con IA, multimodal, RAG, y funciones de conversación
 */

// Русский перевод:
/**
 * Основная боковая панель WriteBee
 * Управляет чатом с AI, мультимодальными функциями, RAG и функциями общения
 */
```

**Ключевые переменные в side_panel.js:**
```javascript
// Испанские комментарии в коде:
let conversationHistory = [];        // История разговоров
let isRecording = false;             // Флаг записи
let mediaRecorder = null;            // Медиарекордер
let audioChunks = [];                // Аудиофрагменты
let attachedImageFile = null;        // Прикреплённое изображение
let attachedPdfFile = null;          // Прикреплённый PDF
let isWebChatMode = false;           // Режим чата с веб-страницей
let lastProcessedDataHash = null;    // Хэш последних обработанных данных
let hasShownMicrophoneInstructions = false; // Показывались ли инструкции микрофона

// Русские эквиваленты названий:
let историяРазговоров = [];
let идетЗапись = false;
let медиаРекордер = null;
let аудиоФрагменты = [];
let прикрепленноеИзображение = null;
let прикрепленныйPDF = null;
let режимВебЧата = false;
let хэшПоследнихДанных = null;
let показаныИнструкцииМикрофона = false;
```

### 🏗️ Архитектура модулей

#### Модуль `ai.js` (AI-сервис):

```javascript
// Испанская структура:
export class AIService {
  constructor() {
    this.model = null;
    this.isInitialized = false;
  }
  
  async initialize() {
    // Инициализация AI модели
  }
  
  async processText(action, text, options = {}) {
    // Обработка текста
  }
}

// Русские комментарии:
export class AIService {
  constructor() {
    this.model = null;           // AI модель
    this.isInitialized = false;  // Флаг инициализации
  }
  
  // Инициализация AI модели
  async initialize() {
    // Загрузка и настройка модели
  }
  
  // Обработка текста с заданным действием
  async processText(action, text, options = {}) {
    // Действия: summarize, translate, rewrite, explain, etc.
  }
}
```

#### Модуль `ragEngine.js` (RAG движок):

```javascript
// Ключевые функции:
class RAGEngine {
  // Извлечение текста со страницы
  extractPageText() { /* ... */ }
  
  // Разделение на чанки
  chunkText(text, chunkSize = 1000) { /* ... */ }
  
  // Векторизация текста (TF-IDF)
  vectorizeText(chunks) { /* ... */ }
  
  // Поиск релевантных чанков
  findRelevantChunks(query, vectors, chunks) { /* ... */ }
}

// Русское описание:
class RAGEngine {
  // Извлекает текст с текущей веб-страницы
  extractPageText() { /* ... */ }
  
  // Разделяет текст на части заданного размера
  chunkText(text, chunkSize = 1000) { /* ... */ }
  
  // Создаёт TF-IDF векторы для текстовых частей
  vectorizeText(chunks) { /* ... */ }
  
  // Находит наиболее релевантные части для запроса
  findRelevantChunks(query, vectors, chunks) { /* ... */ }
}
```

### 🔌 Интеграционные модули

#### Модуль `gmail.js` (интеграция с Gmail):

```javascript
// Испанские комментарии:
export function injectGmailTools() {
  // Внедряет инструменты WriteBee в интерфейс Gmail
}

// Русский перевод:
export function injectGmailTools() {
  // Добавляет инструменты WriteBee в интерфейс Gmail
  // - Кнопки улучшения текста
  // - Контекстное меню
  // - Интеграция с редактором
}
```

#### Модуль `youtube.js` (работа с YouTube):

```javascript
// Ключевые функции:
async function getYouTubeTranscript(videoId) {
  // Получает транскрипт видео YouTube
}

async function summarizeTranscript(transcript) {
  // Суммаризирует транскрипт видео
}

// Русские названия:
async function получитьТранскриптYouTube(videoId) {
  // Извлекает текст из субтитров видео
}

async function суммаризироватьТранскрипт(transcript) {
  // Создаёт краткое содержание транскрипта
}
```

### 🎨 Интерфейсные элементы

#### HTML структура (`side_panel.html`):

```html
<!-- Испанские id и классы -->
<div id="chatMessages" class="chat-messages"></div>
<input id="chatInput" type="text" placeholder="Escribe tu mensaje...">
<button id="sendBtn">Enviar</button>
<button id="voiceBtn" title="Grabar voz">🎤</button>

<!-- Русские эквиваленты (для понимания) -->
<div id="сообщенияЧата" class="сообщения-чата"></div>
<input id="вводЧата" type="text" placeholder="Введите сообщение...">
<button id="кнопкаОтправить">Отправить</button>
<button id="кнопкаГолос" title="Запись голоса">🎤</button>
```

#### CSS классы (`styles.css`):

```css
/* Испанские названия классов */
.chat-message {
  /* Стили сообщения чата */
}

.ai-response {
  /* Стили ответа AI */
}

.user-message {
  /* Стили сообщения пользователя */
}

/* Русское описание назначения */
.chat-message { /* Контейнер сообщения в чате */ }
.ai-response {   /* Стиль для ответов AI */ }
.user-message {  /* Стиль для сообщений пользователя */ }
```

### 🔧 API и события

#### Chrome API использование:

```javascript
// Испанские комментарии:
// Almacenamiento local para historial
chrome.storage.local.get(['conversationHistory'], (result) => {
  // Cargar historial
});

// Русский перевод:
// Локальное хранилище для истории
chrome.storage.local.get(['conversationHistory'], (result) => {
  // Загрузка истории разговоров
});

// AI API вызовы:
chrome.ai.languageModel.create({
  // Конфигурация модели
});

// Русское описание:
chrome.ai.languageModel.create({
  // Создание языковой модели
  // Параметры: размер модели, возможности, etc.
});
```

#### Обработка событий:

```javascript
// Испанские обработчики:
document.addEventListener('click', (e) => {
  // Manejar clics
});

// Русские комментарии:
document.addEventListener('click', (e) => {
  // Обработка кликов по интерфейсу
  // - Кнопки действий
  // - Элементы чата
  // - Меню настроек
});
```

### 🧪 Тестирование и отладка

#### Консольные сообщения:

```javascript
// Испанские логи:
console.log('WriteBee: Inicializando...');
console.error('WriteBee: Error al cargar modelo');

// Русские эквиваленты:
console.log('WriteBee: Инициализация...');
console.error('WriteBee: Ошибка загрузки модели');

// Отладочные сообщения:
if (DEBUG_MODE) {
  console.log('[DEBUG] Estado actual:', state);
  console.log('[DEBUG] Datos procesados:', data);
}

// Русская версия:
if (РЕЖИМ_ОТЛАДКИ) {
  console.log('[ОТЛАДКА] Текущее состояние:', состояние);
  console.log('[ОТЛАДКА] Обработанные данные:', данные);
}
```

#### Обработка ошибок:

```javascript
// Испанский стиль:
try {
  // Código que puede fallar
} catch (error) {
  console.error('Error en procesamiento:', error);
  mostrarErrorAlUsuario('No se pudo procesar la solicitud');
}

// Русский подход:
try {
  // Код, который может вызвать ошибку
} catch (ошибка) {
  console.error('Ошибка обработки:', ошибка);
  показатьОшибкуПользователю('Не удалось обработать запрос');
}
```

### 📚 Словарь терминов

#### AI/ML термины:

| Испанский | Русский | Описание |
|-----------|---------|----------|
| IA | AI/ИИ | Искусственный интеллект |
| modelo | модель | AI модель |
| entrenar | обучать | Обучение модели |
| inferencia | вывод | Процесс получения результата |
| embeddings | эмбеддинги | Векторные представления |

#### Веб-термины:

| Испанский | Русский | Описание |
|-----------|---------|----------|
| extensión | расширение | Chrome расширение |
| pestaña | вкладка | Вкладка браузера |
| DOM | DOM | Объектная модель документа |
| API | API | Интерфейс программирования |
| callback | колбэк | Функция обратного вызова |

#### Функциональные термины:

| Испанский | Русский | Описание |
|-----------|---------|----------|
| resumir | суммаризировать | Создавать краткое содержание |
| traducir | переводить | Перевод текста |
| reescribir | переписывать | Изменение стиля текста |
| explicar | объяснять | Объяснение сложных концепций |
| corregir | исправлять | Исправление ошибок |

### 🛠️ Советы по разработке

#### 1. Стиль кодирования:
```javascript
// Испанский стиль (оригинал):
const nombreVariable = 'valor';
function nombreFuncion(parametro) {
  // lógica
}

// Рекомендуемый русский стиль (для понимания):
// Используйте английские имена переменных, но добавляйте русские комментарии
const variableName = 'value'; // Название переменной
function functionName(parameter) {
  // Логика функции
  // Комментарии на русском для сложных частей
}
```

#### 2. Комментирование:
```javascript
// ПЛОХО: Только испанские комментарии
// Bueno: Mejorar esta función

// ХОРОШО: Английские имена + русские комментарии
// Good: Improve this function
function improveFunction() {
  // Эта функция улучшает текст, добавляя детали и примеры
  // Использует AI API для расширения исходного контента
}
```

#### 3. Документация функций:
```javascript
/**
 * Обрабатывает текст с помощью AI
 * @param {string} action - Действие: 'summarize', 'translate', 'rewrite'
 * @param {string} text - Исходный текст для обработки
 * @param {Object} options - Дополнительные параметры
 * @returns {Promise<string>} - Обработанный текст
 * @throws {Error} - Если AI модель не инициализирована
 */
async function processText(action, text, options = {}) {
  // Реализация
}
```

### 🔄 Миграция на русские комментарии

#### Поэтапный подход:

1. **Этап 1**: Добавить русские комментарии к сложным функциям
2. **Этап 2**: Перевести ключевые переменные (в комментариях)
3. **Этап 3**: Создать словарь терминов для команды
4. **Этап 4**: Постепенно обновлять документацию функций

#### Пример миграции:

```javascript
// ДО: Только испанские комментарии
function procesarTexto(accion, texto) {
  // Lógica de procesamiento
  return resultado;
}

// ПОСЛЕ: Английские имена + русские комментарии
function processText(action, text) {
  // Основная логика обработки текста
  // - Валидация входных данных
  // - Вызов AI API
  // - Обработка результата
  return result;
}
```

### 📖 Дополнительные ресурсы

#### Для изучения кода:

1. **Начните с**: `side_panel.js` - основной интерфейс
2. **Изучите**: `modules/ai.js` - AI ядро
3. **Разберите**: `modules/ragEngine.js` - контекстный поиск
4. **Посмотрите**: `content.js` - интеграция с сайтами

#### Полезные команды для поиска:

```bash
# Поиск испанских комментариев
grep -r "// " *.js | grep -i "español\|comentario"

# Поиск ключевых функций
grep -r "function " *.js | head -20

# Поиск обработчиков событий
grep -r "addEventListener" *.js
```

---

<div align="center">

## 🎯 Итог

Эта документация поможет:
- **Русскоязычным разработчикам** понять код WriteBee
- **Команде** поддерживать единый стиль комментариев
- **Новым контрибьюторам** быстро войти в проект

**Помните**: Сохраняйте английские имена переменных и функций для совместимости, но добавляйте русские комментарии для сложной логики.

[📚 Полная пользовательская документация](ДОКУМЕНТАЦИЯ_RU.md) |
[🚀 Быстрый старт](БЫСТРЫЙ_СТАРТ_RU.md)

</div>