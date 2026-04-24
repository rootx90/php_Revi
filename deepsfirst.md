أهلاً وسهلاً! بما إنك طالب مراجعة سريعة ولذيذة (delicious) من الصفر، ومعاك خبرة سابقة، يلا بينا نفتح الشهية على PHP واحدة واحدة 🍕

هنعمل مراجعة مكثفة: أساسيات + أمثلة + التطورات الحديثة (PHP 8+).

---

## 1. الأساسيات - Basic Syntax
ملف PHP بيبدأ بـ `<?php` وخلاص، وممكن نقفل بـ `?>` لو آخر الملف كله كود، لكن الأفضل ما نقفلش لو كله PHP.

```php
<?php
echo "Hello, World!";  // طباعة
print "Also works";    // برضو طباعة، أبطأ شوية

// تعليق سطر واحد
/* تعليق متعدد الأسطر */
```

كل سطر بينتهي بفاصلة منقوطة `;`.

---

## 2. المتغيرات وأنواع البيانات
المتغيرات تبدأ بعلامة الدولار `$`، وما لهاش نوع ثابت (dynamic typing)، لكن PHP 7 وفوق تدعم type declarations.

```php
$name = "Ahmed";          // string
$age = 25;                // integer
$price = 19.99;           // float
$is_admin = true;         // boolean
$nothing = null;          // null

// Arrays (قديم وجديد)
$colors = array("red", "green", "blue"); // old
$fruits = ["apple", "banana"];           // modern

// Associative array
$user = [
    "name" => "Sara",
    "age" => 30
];

echo $user["name"]; // Sara

// Constants
define("SITE_NAME", "MySite");
const PI = 3.14; // modern way
```

---

## 3. Strings (النصوص) – سريعة كدا
```php
$name = "Ali";
// علامات تنصيص مزدوجة تفهم المتغيرات
echo "Hello, $name"; // Hello, Ali
// المفردة لا تفهم المتغيرات
echo 'Hello, $name'; // Hello, $name

// Concatenation
echo "Hello, " . $name;

// Heredoc (للنصوص الطويلة)
$text = <<<EOD
This is a
multiline string,
$name.
EOD;

// دوال مفيدة
strlen($name);       // الطول
str_replace("Ali", "Omar", $text);
strpos("Hello World", "World"); // موقع
```

---

## 4. Arrays والمصفوفات بشكل لذيذ
```php
$arr = [10, 20, 30];

// إضافة عنصر
$arr[] = 40; // [10,20,30,40]
array_push($arr, 50);

// عدّ العناصر
count($arr);

// ازاي تلف عليها
foreach($arr as $item) {
    echo $item;
}

// Associative
$person = ["name" => "Huda", "city" => "Cairo"];
foreach($person as $key => $value) {
    echo "$key: $value\n";
}

// دوال قوية
array_map(fn($n) => $n*2, $arr);
array_filter($arr, fn($n) => $n > 25);
in_array(20, $arr); // true
```

---

## 5. التحكم - Conditions & Loops
```php
$score = 85;

if ($score >= 90) {
    echo "A";
} elseif ($score >= 80) {
    echo "B";
} else {
    echo "C";
}

// Ternary operator
$result = $score >= 50 ? "Pass" : "Fail";

// Null coalescing (PHP 7+)
$username = $_GET['user'] ?? 'Guest';

// Switch
switch ($color) {
    case 'red':
        echo "Stop";
        break;
    default:
        echo "Go";
}

// Loops
for ($i=0; $i<5; $i++) { echo $i; }
while ($condition) { }
do { } while ($condition);
foreach($array as $item) { }
```

---

## 6. الدوال - Functions
```php
function greet($name, $title = "Mr.") {
    return "Hello, $title $name";
}
echo greet("Ahmed"); // Hello, Mr. Ahmed

// Type hints (PHP 7+)
function add(int $a, int $b): int {
    return $a + $b;
}

// Arrow functions (PHP 7.4+)
$multiply = fn($x, $y) => $x * $y;

// Spread operator
$numbers = [1, 2, 3];
$merged = [0, ...$numbers, 4]; // [0,1,2,3,4]
```

---

## 7. Superglobals – دماغ الفورمز والـ Request
- `$_GET` : بيانات الـ query string
- `$_POST` : بيانات الفورم (POST)
- `$_REQUEST` : الإثنين + cookies
- `$_SERVER` : معلومات السيرفر
- `$_SESSION` & `$_COOKIE`

مثال سريع:
```php
// form.html
<form method="POST" action="process.php">
    <input name="email" type="email">
    <button>Send</button>
</form>

// process.php
$email = htmlspecialchars($_POST['email'] ?? '');
echo "Your email: $email";
```

---

## 8. Sessions & Cookies (فطاير الشغل)
```php
// بداية السشن في كل صفحة محتاجاها
session_start();
$_SESSION['user_id'] = 42;
$_SESSION['cart'] = ['item1', 'item2'];

// كوكيز
setcookie('theme', 'dark', time() + 86400 * 30); // 30 يوم
$theme = $_COOKIE['theme'] ?? 'light';
```

---

## 9. Object-Oriented PHP (من الآخر)
```php
class Car {
    // Properties (PHP 7.4+ typed)
    public string $brand;
    private int $speed = 0;

    // Constructor (PHP 8.0 promoted)
    public function __construct(
        public string $model, 
        private string $engine = "V4"
    ) {
        $this->brand = "Toyota"; // لو عايز تحدد
    }

    // Method
    public function accelerate(int $amount): void {
        $this->speed += $amount;
    }

    // Getter
    public function getSpeed(): int {
        return $this->speed;
    }
}

$car = new Car("Corolla");
$car->accelerate(30);
echo $car->getSpeed(); // 30

// Inheritance
class ElectricCar extends Car {
    public function charge(): string {
        return "Charging...";
    }
}
```

---

## 10. حلويات PHP 8.x اللي تخلي الكود لذيذ
- **Match Expression** (بديل switch القوي)
```php
$status = match($code) {
    200, 201 => 'OK',
    404 => 'Not Found',
    500 => 'Server Error',
    default => 'Unknown',
};
```

- **Nullsafe Operator**
```php
$country = $user?->getAddress()?->getCountry();
```

- **Named Arguments**
```php
function createUser($name, $age, $email) { }
createUser(age: 25, name: "Sara", email: "s@test.com");
```

- **Enum (PHP 8.1)**
```php
enum Status {
    case Draft;
    case Published;
    case Archived;
}
```

---

## مشروع صغير يلم كل ده: حاسبة BMI
ملف `bmi.php`:
```php
<?php
$result = null;
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $weight = (float) ($_POST['weight'] ?? 0);
    $height = (float) ($_POST['height'] ?? 0);
    if ($weight > 0 && $height > 0) {
        $bmi = $weight / ($height * $height);
        $category = match(true) {
            $bmi < 18.5 => 'Underweight',
            $bmi < 25 => 'Normal',
            $bmi < 30 => 'Overweight',
            default => 'Obese',
        };
        $result = "Your BMI is " . number_format($bmi, 2) . " ($category)";
    } else {
        $result = "Please enter valid numbers.";
    }
}
?>
<!DOCTYPE html>
<html>
<body>
    <h2>BMI Calculator</h2>
    <form method="POST">
        Weight (kg): <input name="weight" type="number" step="any"><br>
        Height (m): <input name="height" type="number" step="any"><br>
        <button>Calculate</button>
    </form>
    <?php if ($result): ?>
        <p><strong><?= htmlspecialchars($result) ?></strong></p>
    <?php endif; ?>
</body>
</html>
```

شغّل السيرفر الداخلي وانت في مجلد المشروع:
```bash
php -S localhost:8000
```
وافتح `http://localhost:8000/bmi.php`

---

## خلاصة الحلاوة
ده كان مراجعة مكثفة من الصفر لحد المميزات الحديثة. عشان تكمل:
- راجع PDO للداتابيز
- Composer و autoloading
- Framework زي Laravel لو عايز تنقل للمستوى الأعلى
- PHP The Right Way (موقع رهيب)

