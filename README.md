Тема 1. Числовые типы: int, double, num и математические операции Задания для закрепления
<img width="1920" height="1038" alt="image" src="https://github.com/user-attachments/assets/83f9cbb1-abe5-4335-8343-62499a04c5cd" />


{8A0AB3AD-EA43-4347-812D-22CC18FD1840} png
1 Задание void main() { int ru = 1000; двойной доллар = 81,13;

String rawInput = "450.50"; Двойной? parsedPrice = double.tryParse(rawInput);

двойной товарЦена = ru * доллар; print("До 2 знаков: ${itemPrice.toStringAsFixed(2)}"); // "129.90" }

1тема задание 2
2 Задание void main(){ int Age(String input){ return int.tryParse(input) ?? -1; } печать (Age("25")); print (Age("abc")); }

1тема задание 3
3 Задание void main(){

Двойной плотнокт (int px, двойная плотность){ возврат пикселей / плотности; } int plotnost (int px, int density){ возврат px ~/ плотности; } }

1 тема задание 4
4 Задание void main(){ int sensor (bool sensorA, sensorB, sensorC){ int kod = 0;

if (sensorA) kod |=(1<<0);
if (sensorB) kod |=(1<<1);
if (sensorC) kod |=(1<<2);

return kod;
} int state = sensor(true, false, true); print(state.toRadixString(2)); }

1 тема задание 5
5 Задание void main(){ Bool Raw (INT число){ возврат (число & 1) == 0; } печать (RAW (7)); печать (RAW (36)); }

Тема 2. Строки (String), интерполяция и кодовые точки (Runes)

2 тема 1 задание
1 Задание void main() { String maskEmail(String email) { Части списка = email.split('@'); если (parts.length != 2) возвращает письмо;

String localPart = parts[0]; Домен строки = части[1];

если (localPart.length <= 2) { return localPart.replaceAll(RegExp(r'.'), '*') + '@' + домен; }

String firstChar = localPart[0]; Строка lastChar = localPart[localPart.length - 1]; String stars = '*' * (локальная длина части - 2);

вернуть «$firstChar$stars$lastChar@$domain»; } print(maskEmail("ivanov.flutter@gmail.com")); }

2 тема 2 задание
2 Задание void main() { bool silka(String max){ return max.startsWith('https://'); } принт (силка('htps://porhub.com')); принт(silka('https://maxgovno.ru')); }

2 ТЕМА ЗАДАНИЕ 3
3 Задание void main() { String getMonogram(String fullName) { return fullName .split(' ')
.where((word) => word.isNotEmpty)
.map((word) => word[0].toUpperCase()) .join ('');
}

print (getMonogram («Душаков Иван Лерикович Добрав Омлет»)); }

2 тема задание 4
4 задание void main() { void parseCartItem(String csvRow) {

Список частей = csvRow.split(',');

Имя строки = части[0]; int величина = int.parse(parts[1]); двойная цена = двойной разбор (части[2]);

печать ('Наименование: $name'); print('Количество: $quantity'); print('Стоимость: $price'); } parseCartItem("яблоко,3,150.5"); }

2 тема 5 задание
5 задание void main() { int getRealLength(String text) { возвращает text.runes.length; }

Тема 3. Логический тип (bool) и строгость условий 1 задание 3 тема 1 задание

void main() {

bool isAuthorized = true; bool isEmail = true; bool isBlocked = ложно; bool canAccess = isAuthorized && isEmail && !isBlocked; } 2 задание 3 тема 2 задание 

void main() { bool isBlank(String? input){ возврат ввода == null || input.trim().isEmpty; } }

3 задание 3 тема 3 задание

void main() { bool isdark = ложь; bool toggledark(bool isdark){ Вернитесь !isdark; } }

4 задание 3 тема 4 задание

void main() { внутренний возраст = 33 года; внутреннее вождение = 3;

bool canRentCar = возраст >= 21 год && вождениеОпыт >= 2; }

5 задание 3 тема 5 задание

void main() { int userBalance = 100; bool isBalance = userBalance > 0; print (isBalance); }

Тема 4. Списки (List): списковые включения и spread-операторы изображение

void main() { print('Задание 1: Удаление дубликатов'); Номера списка = '1,1,2,2,3,4,4,5'.split(',').map(int.parse).toList(); Список uniqueNumbers = numbers.toSet().toList(); print('Исходный список: $numbers'); print('Результат: $uniqueNumbers\n');

print («Задание 2: Пагинация среза»); Элементы списка = 'A,B,C,D,E,F,G,H'.split(','); print('Список элементов: $items'); Страница списка = getPage(элементы, 2, 3); print('Страница 2 (размер 3): $page\n');

print ('Задание 3: Сортировка по убыванию'); Списоковые цены = '10.5,45.0,5.2,100.0,23.9'.split(',').map(double.parse).toList(); print('Цены до сортировки: $prices'); prices.sort((a, b) => b.compareTo(a)); print('Цены по убыванию: $prices\n');

print('Задание 4: Поиск слова > 8 символов'); Слова списка = 'Dart,Flutter,Development,Code'.split(','); print('Список слов: $words'); String longWord = words.firstWhere( (слово) => длина слова > 8, илиElse: () => 'Ничего не найдено', ); print('Первое длинное слово: $longWord\n');

print('Задание 5: Генератор List.generate'); Слоты списка = List.generate(10, (index) => 'Слот ${index + 1}'); print('Сгенерированный список:'); принт (слоты); }

//Пагинация List getPage(List list, int page, int pageSize) { int startIndex = (страница - 1) * pageSize; если (startIndex >= list.length || startIndex < 0) возвращает [];

int endIndex = startIndex + pageSize; если (endIndex > list.length) endIndex = list.length;

return list.sublist(startIndex, endIndex); }

Тема 5. Множества (Set) и Словари (Map): парсинг JSON-структур

изображение
void main() { print('Задание 1: Подсчет частоты слов'); Строковый текст = «дротик флаттер дротик код флаттер дарт»; Map<String, int> wordCounts = {};

for (var word in text.split(' ')) { wordCounts[word] = (wordCounts[word] ?? 0) + 1; } print('Текст: "$text"'); print('Результат частоты: $wordCounts\n');

print('Задание 2: Симметрическая разность тегов'); Set setA = 'html,css,js'.split(',').toSet(); Set setB = 'js,node,git'.split(',').toSet();

Set uniqueTags = (setA.difference(setB)).union(setB.difference(setA)); print («Множество A: $setA»); print («Множество B: $setB»); print('Результат разности: $uniqueTags\n');

print ('Задание 3: Безопасное извлечение настроек'); Настройки Map<String, dynamic> = { «тема»: «тёмная», 'fontSize': 14, };

String getSetting(Map<String, dynamic> map, String key, String defaultValue) { значение var = map[key]; return (значение — String) ? значение : defaultValue; }

print('Ищем существующий ключ "theme"): ${getSetting(настройки, "тема", "light")}'); print('Ищем отсутствующий ключ "lang": ${getSetting(settings, "lang", "ru")}\n');

print ('Задание 4: Трансформация карты (Курс доллара к рублю)'); Map<String, double> rubPrices = { «Ноутбук»: 80000.0, «Телефон»: 40000.0, «Книга»: 800,0, }; двойной usdRate = 100,0;

Map<String, double> usdPrices = rubPrices.map( (ключ, значение) => MapEntry(ключ, double.parse((значение / usdRate).toStringAsFixed(2))), ); print('Цены в рублях: $rubPrices'); print('Цены в долларах: $usdPrices\n');

print('Задание 5: Группировка пользователей по городу'); List<Map<String, динамические>> пользователи = [ {'name': 'Иван', 'city': 'Москва'}, {'name': 'Анна', 'city': 'Питер'}, {'name': 'Олег', 'город': 'Москва'}, ];

Map<String, List<Map<String, dynamic>>> groupedUsers = {};

для (var user в пользователях) { Строка city = user['city'] как строка; groupedUsers.putIfAbsent(city, () => []).add(user); }

print('Сгруппированный результат по городам:'); groupedUsers.forEach((город, userList) { print(' $city: $userList'); }); }

Тема 6. Null Safety, Records (кортежи) и Pattern Matching

1 задание

2 задание

изображение
void main() { String? биография; String displayBio = bio ?? 'Информация отсутствует'; print('Если bio null: "$displayBio"');

bio = 'Flutter разработчик'; displayBio = bio ?? 'Информация отсутствует'; print('Если bio содержит текст: "$displayBio"'); }

3 задание

изображение
void main() { String handleJson(Map<String, dynamic> json) { Переключатель возврата (JSON) { {'id': var id} => 'Валидный объект с id = $id', {'error': var error} => 'Объект с полем ошибки: "$error"', _ => 'Неизвестный формат пакета' }; }

Map<String, dynamic> response1 = {'id': 777, 'status': 'active'}; Map<String, dynamic> response2 = {'error': 'Доступ запрещен'};

print(handleJson(response1)); print(handleJson(response2)); }

4 задание

изображение
void main() { двойной runHeavyTask() { print('[Вычисление запущено!] Считаем сложные данные...'); возврат 42,0 * 2,5; } поздний финал двойной дорогой Calculation = runHeavyTask();

print('Шаг 1: Переменная объявлена. Вычислений еще не было.');

print ('Шаг 2: Первое обращение к переменной:'); print('Значение = $expensiveCalculation');

print('Шаг 3: Второе обращение к переменной (берется из кэша):'); print('Значение = $expensiveCalculation'); }

5 задание

изображение
void main() { Список? числа; int firstElement = (числа != null && numbers.isNotEmpty) ? числа[0] : -1; print('Результат для null-списка: $firstElement');

числа = []; firstElement = (числа != null && numbers.isNotEmpty) ? числа[0] : -1; print('Результат для пустого списка: $firstElement');

}

50 Смешанных заданий по обработке данных С 1 по 10 задания: изображение

void main() { двойной вычислениеTotalWithDiscount(double originalPrice) { двойная скидка = оригинал Цена * 0,15;

если (скидка > 500) { скидка = 500; }

возврат оригиналЦена — скидка; } }

изображение
void main() { String formatPrice(double price) { Список деталей = price.toStringAsFixed(2).split('.');

RegExp reg = RegExp(r'(\d{1,3})(?=(\d{3})+(?! \d))'); String formatedInt = parts[0].replaceAllMapped(reg, (Match match) => '${match[1]} ');

вернуть '$formattedInt.${parts[1]} р.'; } }

изображение
void main() { int calculateCashback(int totalAmount) { возврат totalAmount ~/ 100; } }

изображение
void main() { двойной зажим Объём (двойной объём) { объём возврата.зажим (0,0, 1,0); } }

изображение
void main() { двойные байты ToMegabytes(int bytes) { двойные мегабайты = байты / (1024 * 1024); возвращает double.parse (мегабайты.toStringAsFixed(1)); } }

изображение
void main() { двойной вычисление Progress(int current, int total) { если (итого <= 0) возвращает 0,0; возврат (текущий / общей).зажим(0,0, 1,0); } }

изображение
void main() { int roundToNextTen(int number) { возврат (номер / 10).ceil() * 10; } }

изображение
void main() { двойная вычислительностьСтоимость доставки(двойное расстояниеКм) { двойная базовая стоимость = 200,0; если (distanceKm <= 5) { возврат базовой стоимости; } туда и обратно базовая стоимость + (расстояниеКм - 5) * 30,0; } }

изображение
void main() { bool isBlockDivisible(int packageSizeInBytes) { return packageSizeInBytes % 1024 == 0; } }

изображение
void main() { Map<String, int> parsePriceRange(String priceText) { окончательный regExp = RegExp(r'\d+'); финальные совпадения = regExp.allMatches(priceText).map((m) => int.parse(m.group(0)!)). toList();

return { 'min': matches.isNotEmpty ? совпадения[0] : 0, 'макс': совпадения. длина > 1 ? матчей[1] : 0, }; } }

С 11 по 20

изображение
void main() { bool validatePassword(String password) { конечный регулярный регистр = RegExp(r'^(?=.[A-Z])(?=.\d). {8,}$'); возврат regex.hasMatch(password); } }

изображение
void main() { String cleanSearchInput(String input) { возврат ввода .toLowerCase() .replaceAll(RegExp(r'[#$%]'), '') .replaceAll(RegExp(r'\s+'), ' ')
.trim(); } }

изображение
void main() { String shortAuthorName(String fullName) { Список деталей = fullName.trim().split(RegExp(r'\s+')); если (parts.length < 3) возвращает fullName; return '${parts[0]} ${parts[1][0]}. ${parts[2][0]}.'; } }

изображение
void main() { int parseHexColor(String hexStr) { String cleanHex = hexStr.replaceAll('#', ''); если (cleanHex.length == 6) { cleanHex = 'FF$cleanHex'; } возврат int.parse (cleanHex, радикс: 16); } }

изображение
void main() { String formatTimer(int seconds) { int minutes = секунды ~/ 60; int remainingSeconds = секунды % 60;

String pad(int value) => value.toString().padLeft(2, '0'); return '${pad(minutes)}:${pad(remainingSeconds)}'; } }

изображение
void main() { String hidePhoneNumber(String phone) {

если (phone.length != 12) ответный телефон; возврат '${phone.substring(0, 2)} (${phone.substring(2, 5)}) *--${phone.substring(10)}'; } }

изображение
void main() { bool hasCyrillic(String text) { для (int i = 0; i < text.length; i++) { int codeUnit = text.codeUnitAt(i); если ((codeUnit >= 0x0400 && codeUnit <= 0x04FF) || codeUnit == 0x0501) { вернитесь в истину; } } возврат ложного; } }

изображение
void main() { String slugify(Строковый текст) { Финальный транслит = { 'а': 'a', 'б': 'b', 'в': 'v', 'г': 'g', 'д': 'd', 'е': 'e', 'ё': 'йо', 'ж': 'zh', 'з': 'z', 'и': 'i', 'й': 'i', 'к': 'k', 'л': 'l', 'м': 'm', 'н': 'n', 'о': 'o', 'п': 'p', 'р': 'r', 'с', 'т': 't', 'у': 'u', 'ф': 'f', 'х': 'kh', 'ц': 'ts', 'ч': 'ch', 'ш', 'ш', 'щ': 'шч', 'ы': 'y', 'э': 'e', 'ю': 'ю', 'я': 'я' };

Результат строки = text.toLowerCase();

translit.forEach((cyr, lat) { result = result.replaceAll(cyr, lat); });

Результат возврата .replaceAll(RegExp(r'[^a-z0-9\s-]'), '') .trim() .replaceAll(RegExp(r'\s+'), '-'); } }

изображение
void main() { int countWords(Строковый текст) { если (text.trim().isEmpty) возвращает 0; return text.trim().split(RegExp(r'\s+')).length; } }

изображение
void main() { Извлечение спискаHashtags(String text) { последний regex = RegExp(r'#\w+'); Возвращает regex.allMatches(text).map((match) => match.group(0)!). toList(); } }

С 21 по 30

изображение
void main() { print('=== ТЕСТИРОВАНИЕ БЛОКА 3: Списки, пагинация и фильтрация ===\n');

Конечные продукты = [ Продукт (название: 'iPhone 15', цена: 80000, рейтинг: 4.8, категория: 'Электроника', isAvailable: true), Продукт (название: 'Чехол для телефона', цена: 500, рейтинг: 4.1, категория: 'Аксессуары', isAvailable: false), Продукт (название: 'MacBook Pro', цена: 200000, рейтинг: 4,9, категория: 'Электроника', isAvailable: true), Продукт (название: 'Коврик для мыши', цена: 1200, рейтинг: 4,5, категория: 'Аксессуары', isAvailable: true), Продукт (название: 'Книга по Dart', цена: 2500, рейтинг: 4,7, категория: 'Книги', isAvailable: false), ];

print('21. Фильтр цен (1000 - 50000):'); окончательная фильтрацияByPrice = filterByPriceRange (продукты, 1000, 50000); для (var p в filteredByPrice) { print(' - ${p.name}: ${p.price} руб.'); }

print('\n22. Только активные задачи To-Do:'); Окончательные задачи = [ TodoItem('Купить молоко', ложно), TodoItem('Сдать проект во Flutter', правда), TodoItem('Помыть машину', false), ]; final activeTodos = getActiveTodos(todos); for (var t in activeTodos) { print(' - ${t.task} (Выполнено: ${t.isCompleted})'); }

print('\n23. Инверсия порядка сообщений (на месте):'); финальные чаты = ['Привет!', 'Как дела?', 'Все отлично, пишу код на Dart', 'Супер!']; print(' До: $chats'); reverseChatsInPlace(чаты); print(' После: $chats');

print('\n24. Объединение баннеров через spread (...):'); финальная система Promos = ['Баннер 1: Скидка 10%', 'Баннер 2: Черная Пятница']; final personalPromos = ['Баннер 3: Персональный промокод']; final allBanners = combineBanners(systemPromos, personalPromo); print(' Все баннеры: $allBanners');

print('\n25. Товар с наивысшим рейтингом (.reduce):'); окончательный topRated = findTopRatedProduct(products); print(' - ${topRated.name} (Рейтинг: ${topRated.rating})');

print('\n26. Вставка рекламы после каждого 5-го элемента ленты:'); final newsFeed = List.generate(12, (index) => 'Новость No${index + 1}'); финальная лентаWithAds = insertAds(newsFeed, '=== РЕКЛАМНЫЙ БАННЕР ==='); for (var item in feedWithAds) { print(' $item'); }

print('\n28. Уникальные категории товаров:'); окончательные uniqueCategories = getUniqueCategories(products); print(' Список: $uniqueCategories');

print('\n29. Сортировка (Сначала в наличии, затем по возрастанию цены):'); окончательное сортированное товары = List.from(products); sortCatalog(sortedProducts); для (var p в sortedProducts) { print(' - В наличии: ${p.isAvailable.toString().padRight(5)} | Цена: ${p.price.toString().padRight(6)} | ${p.name}'); }

print('\n30. Разбиение 25 элементов на пачки по 10:'); final longList = List.generate(25, (index) => 'Элемент $index'); конечные части = chunkList (longList, 10); для (int i = 0; i < chunks.length; i++) { print(' Страница ${i + 1}: ${chunks[i]}'); } }

класс Продукт { имя финальной строки; окончательная двойная цена; финальный двойной рейтинг; финальная категория струнных; окончательный bool доступен;

Product({ требуемые this.name, требуется эта цена, требуется. рейтинг, требуется. категория, требуется this.isAvailable, }); }

класс TodoItem { финальная задача String; окончательный буль: завершено;

TodoItem(this.task, this.isCompleted); }

Фильтр спискаByPriceRange(Пункты списка, двойная мин, двойной максимум) { return items.where((item) => item.price >= min && item.price <= max).toList(); }

List getActiveTodos(List todos) { return todos.where(todo) => !todo.isCompleted).toList(); }

void reverseChatsInPlace(List chatMessages) { int слева = 0; int справа = chatMessages.length - 1; пока (слева < правой) { String temp = chatMessages[left]; chatMessages[left] = chatMessages[справа]; chatMessages[справа] = временно; left++; Верно--; } }

Список combineBanners(Список промобаннеров, список personalBanners) { Вернуться [... промоБаннеры, ... personalBanners]; }

Поиск продуктаTopRatedProduct(Список продуктов) { если (products.isEmpty) бросает Exception("Список товаров пуст"); return products.reduce((currentMax, product) => product.rating > currentMax.rating ? product: currentMax); }

List insertAds(Список новостей, String adBanner) { Результат списка = []; для (int i = 0; i < news.length; i++) { result.add(новости[i]); если ((i + 1) % 5 == 0) { result.add(adBanner); } } результат возврата; }

Список getUniqueCategories (Список продуктов) { return products.map((p) => p.category).toSet().toList(); }

void sortCatalog(Список продуктов) { products.sort((a, b) { если (a.isAvailable != b.isAvailable) { Возврат доступен ? -1 : 1; // Доступные товары перемещаются наверх } возврат a.price.compareTo(b.price); // При равной доступности — сортировка по цене }); }

List<List> chunkList(List list, int chunkSize) { Список<список> чанки = []; для (int i = 0; i < list.length; i += chunkSize) { int end = (i + chunkSize < list.length) ? i + chunkSize : list.length; chunks.add(list.sublist(i, конец)); } возврата кусков; }

С 31 по 40

изображение
void main() { print('ТЕСТИРОВАНИЕ БЛОКА 4: Map, JSON-сериализация и кэширование\n');

print('31. Десериализация профиля (с пустым/поврежденным JSON):'); final Map<String, dynamic> brokenJson = {'id': null, 'name': null}; окончательный профиль = UserProfile.fromJson(brokenJson); print(' - ID: ${profile.id}, Имя: ${profile.name}, Премиум: ${profile.isPremium}');

print('\n32. Список конвертации в Map<int, User>:'); окончательный список пользователей = [ User(101, 'Алексей'), User(102, 'Мария'), User(103, 'Иван'), ]; final usersMap = mapUsersById(usersList); usersMap.forEach((id, user) => print(' - Ключ (ID): $id -> Значение (Имя): ${user.name}'));

print('\n33. Слияние профилей (Сервер в приоритете):'); final localSettings = {'theme': 'dark', 'notifications': true, 'lang': 'ru'}; final serverSettings = {'notifications': false, 'lang': 'en'}; final mergedSettings = mergeProfiles(localSettings, serverSettings); print(' - Итоговые настройки: $mergedSettings');

print('\n34. Очистка словаря от null перед отправкой:'); final Map<String, dynamic> requestBody = { 'title': 'Новый пост', 'описание': null, 'просмотров': 0, 'authorId': null, }; final cleanedBody = removeNullValues(requestBody); print(' - Исходный: $requestBody'); print(' - Очищенный: $cleanedBody');

print('\n35. Тестирование LRU-кэша страниц (лимит 5):'); окончательный кэш = ScreenCache(); cache.openScreen('Главная'); cache.openScreen('Каталог'); cache.openScreen('Корзина'); cache.openScreen('Профиль'); cache.openScreen('Настройки'); print(' - Добавлено 5 страниц: 
c
a
c
h
e
.
h
i
s
t
o
r
y
′
)
;
c
a
c
h
e
.
o
p
e
n
S
c
r
e
e
n
(
′
К
а
т
а
л
о
г
′
)
;
p
r
i
n
t
(
′
−
О
т
к
р
ы
л
и
"
К
а
т
а
л
о
г
"
п
о
в
т
о
р
н
о
(
п
е
р
е
м
е
с
т
и
л
с
я
в
к
о
н
е
ц
)
:
{cache.history}'); cache.openScreen('Очередь_Заказов'); print(' - Добавили 6-ю страницу (вытеснилась "Главная"): ${cache.history}');

print('\n36. Инверсия словаря (Значения -> Ключи):'); окончательные коды = {'RU': 'Россия', 'USA': 'USA', 'DE': 'Германия'}; final invertedCodes = invertMap(codes); print(' - Исходный: $codes'); print(' - Инвертированный: $invertedCodes');

print('\n37. Общая сумма затрат по категориям товаров:'); финальная корзина Товары = [ {'name': 'Смартфон', 'category': 'Электроника', 'price': 60000.0}, {'name': 'Наушники', 'category': 'Электроника', 'price': 15000.0}, {'name': 'Футболка', 'category': 'Одежда', 'price': 2500.0}, {'name': 'Книга', 'category': 'Книги', 'price': 1200.0}, {'name': 'Джинсы', 'category': 'Одежда', 'price': 4500.0}, ]; окончательная категорияTotals = вычислениеTotalByCategory(cartItems); categoryTotals.forEach((cat, total) => print(' - Категория: $cat -> Сумма: $total руб.'));

print('\n38. Валидация JSON-ответа сервера:'); final Map<String, dynamic> validResponse = {'status': 'success', 'data': [], 'timestamp': 1700000000}; final Map<String, dynamic> invalidResponse = {'status': 'error', 'message': 'Not Found'}; print(' - Ответ 1 валидный? 
v
a
l
i
d
a
t
e
J
s
o
n
F
i
e
l
d
s
(
v
a
l
i
d
R
e
s
p
o
n
s
e
)
′
)
;
p
r
i
n
t
(
′
−
О
т
в
е
т
2
в
а
л
и
д
н
ы
й
?
{validateJsonFields(invalidResponse)}');

print('\n39. Группировка подкатегорий по parentId:'); окончательные плоские категории = [ FlatCategory(1, null, 'электроника'), FlatCategory(2, null, 'Одежда'), FlatCategory(3, 1, 'Смартфоны'), FlatCategory(4, 1, 'Ноутбуки'), FlatCategory(5, 2, 'Обувь'), ]; финальная категорияДерево = buildCategoryTree(плоскиекатегории); categoryTree.forEach((parentId, list) { final parentName = parentId == null ? 'Корень': 'ID родителя $parentId'; final childrenNames = list.map((c) = > c.name).toList(); print(' - Уровень [$parentName]: $childrenNames'); });

print('\n40. Сериализация фильтров в query-строку URL:'); окончательные фильтры = {'brand': 'Apple', 'minPrice': 50000, 'поисковый запрос': 'pro max'}; final urlQuery = serializeFilterToUrl(filters); print(' - Строка параметров: $urlQuery'); }

класс User { окончательный int id; имя финальной строки; User(this.id, this.name); }

класс FlatCategory { окончательный int id; Финальный интеллект? parentId; имя финальной строки; FlatCategory(this.id, this.parentId, this.name); }

класс UserProfile { окончательный int id; имя финальной строки; окончательный bool — Premium;

UserProfile.fromJson (Map<String, dynamic> json) : id = json['id'] как int? ?? 0, name = json['name'] как String? ?? "Гость", isPremium = json['isPremium'] как bool? ?? ложь; }

Map<int, User> mapUsersById(Список пользователей) { return { for (var user in users) user.id : user }; }

Map<String, dynamic> mergeProfiles(Map<String, >dynamic, localCache, Map<String, dynamic>serverData) { Вернуться {... localCache, ... serverData}; }

Map<String, dynamic> removeNullValues(Map<String, dynamic> jsonMap) { возвращает Map<String, dynamic>.from(jsonMap).. removeWhere((ключ, значение) => значение == null); }

класс ScreenCache { окончательный список _cache = [];

void openScreen(String screenName) { _cache.remove (screenName); _cache.add(screenName);

if (_cache.length > 5) {
  _cache.removeAt(0);      
}
}

Список получить историю => List.unmodifiable(_cache); }

Map<String, String> invertMap(Map<String, String> original) { возвращает original.map((ключ, значение) => MapEntry(значение, ключ)); }

Map<String, double> calculateTotalByCategory(List<Map<String, dynamic>> items) { итоговые суммы Map<String, double> = {}; для (var элемент в элементах) { final String category = item['category'] как String? ?? 'Разное'; итоговая двойная цена = (item['price'] как число? ?? 0.0).toDouble(); totals[category] = (totals[category] ?? 0.0) + цена; } суммы возврата; }

bool validateJsonFields(Map<String, dynamic> json) { final requiredKeys = {'status', 'data', 'timestamp'}; return requiredKeys.every((key) => json.containsKey(key)); }

Map<int?, List> buildCategoryTree(категории списка) { final Map<int?, List> tree = {}; для (var cat в категориях) { tree.putIfAbsent(cat.parentId, () => []).add(cat); } дерево возврата; }

String serializeFilterToUrl(Map<String, dynamic> filters) { return filters.entries .map((e) => '${Uri.encodeComponent(e.key)}=${Uri.encodeComponent(e.value.toString())}') .join ('&'); }

С 41 по 50 НАКОНЕЦ-ТО УРААА

изображение
void main() { print ('ТЕСТИРОВАНИЕ БЛОКА 5: Sound Null Safety, Records и пайплайны\n');

print ('41. Парсер геолокации через Record:'); конечные координаты = разбор геолокации("54.01, 38.29"); если (координаты != null) { print(' - Широта (лат): ${coords.$1}, Долгота (lon): ${coords.$2}'); }

print('\n42. Резолвер состояний загрузки:'); print(' - Состояние 1: ${getStatusMessage((isLoading: true, hasError: false)}'); print(' - Состояние 2: ${getStatusMessage((isLoading: false, hasError: true)}'); print(' - Состояние 3: ${getStatusMessage((isLoading: false, hasError: false)}');

print('\n43. Безопасная цепочка вызовов deep null:'); final sampleUser = User(Company(Address('улица Пушкина'))); Пользователь? nullUser; print(' - С данными: 
g
e
t
U
s
e
r
S
t
r
e
e
t
(
s
a
m
p
l
e
U
s
e
r
)
′
)
;
p
r
i
n
t
(
′
−
N
u
l
l
−
о
б
ъ
е
к
т
:
{getUserStreet(nullUser)}');

print('\n45. Деструктуризация точек в цикле для:'); последний пунктСписок = [(10, 20), (35, 45), (100, 200)]; processPoints(pointList);

print('\n46. Обмен значений через кортежи:'); int a = 5; int b = 10; print(' - До: a = $a, b = $b'); (a, b) = (b, a); print(' - После: a = $a, b = $b');

print('\n47. Валидатор формы регистрации:'); final formResult = validateRegistrationForm("user@example.com", "123", "123"); print(' - Форма валидна? 
f
o
r
m
R
e
s
u
l
t
.
i
s
V
a
l
i
d
′
)
;
p
r
i
n
t
(
′
−
О
ш
и
б
к
и
:
{formResult.errors}');

print('\n48. Обработка диапазона громкости через условия (когда):'); print(' - Громкость 90: 
g
e
t
V
o
l
u
m
e
S
t
a
t
u
s
(
90
)
′
)
;
p
r
i
n
t
(
′
−
Г
р
о
м
к
о
с
т
ь
5
:
{getVolumeStatus(5)}'); print(' - Громкость 50: ${getVolumeStatus(50)}');

print('\n49. Пайплайн очистки телефонной книги:'); final dirtyNumbers = ['+7 (999) 123-45-67', null, ' ', '8-999-123-45-67', '+7(999)1234567']; final cleanBook = cleanPhoneBook(dirtyNumbers); print(' - Исходный: $dirtyNumbers'); print(' - Уникальные очищенные номера: $cleanBook');

print('\n50. Аналитический модуль корзины:'); окончательные покупкиКорзина = [ {'name': 'Кроссовки', 'category': 'Обувь', 'price': 5000.0, 'count': 1, 'discount': 10.0}, // 5000 - 10% = 4500 {'name': 'Носки', 'category': 'Одежда', 'price': 300.0, 'count': 3, 'discount': 0.0}, // 900 {'name': 'Шоколадка', 'категория': 'Еда', 'цена': 150,0, 'count': 2, 'скидка': 20,0}, // 300 - 20% = 240 ]; конечная аналитика = analyzeCart(shoppingCart); print(' - Итого к оплате (всего): 
a
n
a
l
y
t
i
c
s
.
t
o
t
a
l
р
у
б
.
′
)
;
p
r
i
n
t
(
′
−
С
э
к
о
н
о
м
л
е
н
о
(
d
i
s
c
o
u
n
t
A
m
o
u
n
t
)
:
{analytics.discountAmount} руб.'); print(' - Бесплатная доставка? ${analytics.isFreeDelivery}'); }

класс User { Финальная рота? рота; User(this.company); }

класс Рота { Последний адрес? адрес; Компания (this.address); }

Адрес класса { Финальная струна? улица; Адрес (this.street); }

(двойная широта, двойной лон)? parseGeolocation(String coordsStr) { финальные части = координатыStr.split(','); если (части.длина != 2) возвращает null;

окончательная lat = double.tryParse(parts[0].trim()); final lon = double.tryParse(parts[1].trim());

если (lat == null || lon == null) возвращает null; return (широта, лон); }

String getStatusMessage(({bool isLoading, bool hasError}) state) { Возвратный переключатель (состояние) { (isLoading: true, hasError: _) => "Идет загрузка данных...", (isLoading: false, hasError: true) => "Произошла ошибка при загрузке.", (isLoading: false, hasError: false) => "Данные успешно отображены." }; }

Строка getUserStreet(User? user) { Вернуть пользователя?. Компания?. адрес?. улица?? "Адрес не указан"; }

void processPoints(List<(int x, int y)> points) { для (var (x, y) в пунктах) { print(' - Извлечена точка -> X: $x, Y: $y'); } }

({bool isValid, ошибки списка}) validateRegistrationForm(Строковое письмо, Строковый пароль, Строка подтвержденияПароль) { окончательные ошибки списка = [];

если (!email.contains('@')) errors.add("Неверный формат Email"); если (password.length < 6) errors.add("Пароль должен быть не менее 6 символов"); если (пароль != confirmPassword) errors.add("Пароли не совпадают");

return (isValid: errors.isEmpty, errors: error); }

String getVolumeStatus(int volume) { Возвратный переключатель (громкость) { int v когда v > 80 => «Слишком громко!», int v когда v < 10 => «Слишком тихо!», _ => "Оптимальная громкость" }; }

Установить cleanPhoneBook(List<String?> dirtyPhones) { вернуть dirtyPhone .whereType() // Избавляемся от null значений .map((phone) => phone.replaceAll(RegExp(r'\D'), '')) // Удаляем всё, кроме цифр .where((phone) => phone.isNotEmpty) // Отсекаем пустые строки .toSet(); // Оставляем только уникальные значения }

({двойной total, double discountAmount, bool isFreeDelivery}) analyzeCart(List<Map<String, dynamic>> cart) { двойная суммаБез скидки = 0,0; двойной финалTotal = 0,0;

for (var item in cart) { итоговая двойная цена = (item['price'] как число? ?? 0.0).toDouble(); окончательный int count = (элемент['count'] как int? ?? 1); финальная двойная скидкаПроцент = (товар['скидка'] как номер? ?? 0.0).toDouble();

final double originalCost = price * count;
totalWithoutDiscount += originalCost;

final double discountAmountForPosition = originalCost * (discountPercent / 100.0);
finalTotal += (originalCost - discountAmountForPosition);
}

итоговая двойная суммаDiscountAmount = totalWithoutDiscount - finalTotal; final bool isFreeDelivery = finalTotal >= 2000.0;

Возврат ( всего: финал Всего, discountAmount: totalDiscountAmount, isFreeDelivery: isFreeDelivery ); }

отдельно 44

изображение
void main() {

окончательный динамический ответSuccessCode = 200; окончательный динамический ответServerStringError = «Внутренняя ошибка сервера (500)»; окончательный динамический ответJsonData = { 'id': 777, 'title': 'Изучаем Flutter и Dart в 2026 году', «Статус»: «опубликовано» }; окончательный динамический ответНеизвестныйТип = 45,67;

print(handleApiResponse(responseSuccessCode)); print(handleApiResponse(responseServerStringError)); print(handleApiResponse(responseJsonData)); print(handleApiResponse(responseUnknownType)); }

Строковый handleApiResponse(динамический ответ) { Возвратный переключатель (ответ) { int code => "Код ответа сервера (int): $code", Ошибка строки => "Текстовая ошибка (String): $error", Данные карты => "Успешно получена карта данных (Map). Количество ключей: ${data.length}", _ => "Ошибка: Неизвестный или неподдерживаемый тип ответа API" }; }
