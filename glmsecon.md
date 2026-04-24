# مراجعة PHP - من الصفر 

خليني أعطيك مراجعة سريعة ومكثفة، وبعدها هعملك ملف HTML تفاعلي فيه كل الأمثلة:

---

## 1. Syntax الأساسي

```php
<?php
// كل كود PHP يبدأ بـ <?php وينتهي بـ ?>

// الطباعة
echo "Hello World";          // الأكثر استخداماً
print "Hello World";         // بديل ثاني

// تعليقات
// تعليق سطر واحد
# تعليق سطر واحد (أقل شيوعاً)
/* تعليق
   متعدد الأسطر */
?>
```

**مهم:** PHP يُنفذ على السيرفر، والنتيجة HTML ترجع للمتصفح.

---

## 2. المتغيرات

```php
<?php
$name = "Ahmed";          // String
$age = 25;                // Integer
$salary = 5000.50;        // Float
$isStudent = true;        // Boolean
$nothing = null;          // Null

// تسمية المتغيرات
$myName = "Ali";          // camelCase ✅
$my_name = "Ali";         // snake_case ✅
$MyName = "Ali";          // PascalCase ✅
// $2name = "Ali";        // ❌ لا يبدأ برقم
?>
```

**نقطة مهمة:** المتغيرات في PHP **case-sensitive** يعني `$name` ≠ `$Name`

---

## 3. Data Types

```php
<?php
// String
$str = "Hello";
$str2 = 'World';          // Single quotes = نص عادي
$str3 = "Hello $name";    // Double quotes = يفسر المتغيرات ✅

// Integer
$num = 42;
$num2 = -10;
$num3 = 0x1A;             // Hexadecimal = 26

// Float
$price = 99.99;

// Boolean
$active = true;           // true أو false (case-insensitive)

// Array
$colors = ["red", "green", "blue"];

// Object
class Person {}
$person = new Person();

// NULL
$x = null;

// فحص النوع
gettype($age);            // "integer"
is_string($name);         // true
is_int($age);             // true
is_array($colors);        // true
?>
```

---

## 4. Constants

```php
<?php
// الطريقة القديمة
define("SITE_NAME", "My Website");
define("MAX_USERS", 100);
echo SITE_NAME;           // "My Website"

// الطريقة الحديثة (PHP 5.3+)
const DB_HOST = "localhost";
const DB_NAME = "mydb";

// الفرق: const تُعرف في compile time
//        define تُعرف في runtime

// Magic Constants (تبدأ وتنتهي بـ __)
echo __FILE__;            // مسار الملف
echo __LINE__;            // رقم السطر الحالي
echo __DIR__;             // مسار المجلد
?>
```

---

## 5. Operators

```php
<?php
// === Arithmetic ===
$a + $b;    $a - $b;    $a * $b;    $a / $b;    $a % $b;    $a ** $b;

// === Assignment ===
$x = 10;
$x += 5;    // $x = 15
$x -= 3;    // $x = 12
$x *= 2;    // $x = 24
$x++;       // $x = 25 (post-increment)
++$x;       // $x = 26 (pre-increment)

// === Comparison ===
$a == $b;   // Equal (قيمة فقط)
$a === $b;  // Identical (قيمة + نوع) ⭐ الأفضل
$a != $b;   // Not equal
$a !== $b;  // Not identical
$a < $b;    $a > $b;    $a <= $b;    $a >= $b;

// === Logical ===
$a && $b;   // AND
$a || $b;   // OR
!$a;        // NOT
$a and $b;  // AND (أقل أولوية)
$a or $b;   // OR  (أقل أولوية)

// === Null Coalescing (PHP 7+) ⭐ مهم جداً ===
$username = $_GET["user"] ?? "guest";
// لو $_GET["user"] موجود وغير null -> استخدمه
// غير ذلك -> "guest"

// === Spaceship (PHP 7+) ===
echo 1 <=> 2;   // -1 (أقل)
echo 2 <=> 2;   // 0  (يساوي)
echo 3 <=> 2;   // 1  (أكبر)

// === String ===
echo "Hello" . " World";    // Concatenation
$str = "Hello";
$str .= " World";            // $str = "Hello World"
?>
```

---

## 6. Control Structures

```php
<?php
// === if / elseif / else ===
$grade = 85;

if ($grade >= 90) {
    echo "Excellent";
} elseif ($grade >= 80) {
    echo "Very Good";
} elseif ($grade >= 70) {
    echo "Good";
} else {
    echo "Fail";
}

// === Shorthand (بدون أقواس) ===
if ($age >= 18):
    echo "Adult";
else:
    echo "Minor";
endif;

// === Match (PHP 8+) ⭐ بديل أفضل لـ switch ===
$status = match($grade) {
    90, 91, 92, 93, 94, 95, 96, 97, 98, 99, 100 => "Excellent",
    default => "Other"
};

// الأفضل مع ranges:
$status = match(true) {
    $grade >= 90 => "Excellent",
    $grade >= 80 => "Very Good",
    $grade >= 70 => "Good",
    default => "Fail"
};

// === switch (القديم) ===
$day = "Monday";
switch ($day) {
    case "Monday":
    case "Tuesday":
    case "Wednesday":
    case "Thursday":
    case "Friday":
        echo "Working day";
        break;
    case "Saturday":
    case "Sunday":
        echo "Weekend";
        break;
    default:
        echo "Invalid day";
}

// === Ternary ===
$result = ($age >= 18) ? "Adult" : "Minor";

// === Nested Ternary (تجنبه، استخدم match بدلاً منه) ===
$level = $score > 90 ? "A" : ($score > 80 ? "B" : "C");
?>
```

---

## 7. Loops

```php
<?php
// === for ===
for ($i = 0; $i < 10; $i++) {
    echo $i;  // 0123456789
}

// === while ===
$i = 0;
while ($i < 10) {
    echo $i++;
}

// === do-while (يُنفذ مرة واحدة على الأقل) ===
$i = 0;
do {
    echo $i++;
} while ($i < 10);

// === foreach (للمصفوفات) ⭐ الأكثر استخداماً ===
$colors = ["red", "green", "blue"];
foreach ($colors as $color) {
    echo $color;
}

// مع key
$user = ["name" => "Ahmed", "age" => 25];
foreach ($user as $key => $value) {
    echo "$key: $value";
}

// === break و continue ===
for ($i = 0; $i < 10; $i++) {
    if ($i === 5) continue;  // يتخطى 5
    if ($i === 8) break;     // يوقف اللوب
    echo $i;
}
// النتيجة: 0123467

// === break مع مستوى (nested loops) ===
for ($i = 0; $i < 3; $i++) {
    for ($j = 0; $j < 3; $j++) {
        if ($j === 1) break 2;  // يخرج من اللوبين
        echo "$i-$j ";
    }
}
// النتيجة: 0-0
?>
```

---

## 8. Arrays (مهم جداً)

```php
<?php
// === Indexed Array ===
$fruits = ["Apple", "Banana", "Orange"];
$fruits[] = "Mango";           // إضافة في النهاية
array_push($fruits, "Grape");  // نفس الشيء

// === Associative Array ===
$user = [
    "name" => "Ahmed",
    "age" => 25,
    "email" => "ahmed@mail.com"
];

// === Multidimensional Array ===
$students = [
    ["name" => "Ali", "grade" => 90],
    ["name" => "Sara", "grade" => 85],
];

// === أشهر الدوال ⭐ ===
count($fruits);                    // 3
array_merge($arr1, $arr2);         // دمج
array_unique($fruits);             // إزالة المكررات
array_reverse($fruits);            // عكس
array_keys($user);                 // ["name", "age", "email"]
array_values($user);               // ["Ahmed", 25, "ahmed@mail.com"]
in_array("Apple", $fruits);        // true
array_search("Apple", $fruits);    // index = 0
array_slice($fruits, 0, 2);        // ["Apple", "Banana"]
array_splice($fruits, 1, 1);       // يحذف العنصر (مُعدّل الأصل)
sort($fruits);                     // ترتيب تصاعدي (يُعدّل الأصل)
rsort($fruits);                    // ترتيب تنازلي
asort($user);                      // ترتيب حسب القيمة (يحافظ على الـ keys)
ksort($user);                      // ترتيب حسب الـ keys
array_map(fn($x) => strtoupper($x), $fruits);  // تطبيق دالة
array_filter($nums, fn($n) => $n > 10);        // فلترة
array_reduce($nums, fn($carry, $n) => $carry + $n, 0);  // تقليل

// === Spread Operator (PHP 7.4+) ===
$arr1 = [1, 2, 3];
$arr2 = [...$arr1, 4, 5];  // [1, 2, 3, 4, 5]

// === Destructuring (PHP 7.1+) ===
[$a, $b, $c] = [1, 2, 3];
["name" => $name, "age" => $age] = $user;

// === Array Functions للstackoverflow ===
// حذف عنصر معين
unset($fruits[1]);               // يحذف Banana لكن يترك gap
$fruits = array_values($fruits); // إعادة ترتيب الـ indexes

// التحقق من وجود key
isset($user["name"]);            // true
array_key_exists("name", $user); // true

// explode و implode ⭐⭐
$str = "red,green,blue";
$arr = explode(",", $str);       // ["red", "green", "blue"]
$back = implode(" - ", $arr);    // "red - green - blue"

// json
$json = json_encode($user);      // تحويل لـ JSON string
$decoded = json_decode($json, true);  // تحويل لـ array
?>
```

---

## 9. Strings

```php
<?php
$name = "Ahmed";

// === طرق الكتابة ===
echo 'Hello $name';              // Hello $name (نص عادي)
echo "Hello $name";              // Hello Ahmed (يفسر المتغيرات)
echo "Hello {$name}s";           // Hello Ahmeds (مع نص مجاور)
echo "Hello " . $name;           // Hello Ahmed (concatenation)

// === أشهر الدوال ===
strlen("Hello");                 // 5
strtoupper("hello");             // "HELLO"
strtolower("HELLO");             // "hello"
ucfirst("hello world");          // "Hello world"
ucwords("hello world");          // "Hello World"
trim("  hello  ");               // "hello"
ltrim("  hello  ");              // "hello  "
rtrim("  hello  ");              // "  hello"
str_replace("world", "PHP", "Hello world");  // "Hello PHP"
str_contains("Hello", "lo");     // true (PHP 8+)
str_starts_with("Hello", "He");  // true (PHP 8+)
str_ends_with("Hello", "lo");    // true (PHP 8+)
substr("Hello World", 0, 5);     // "Hello"
strpos("Hello", "l");            // 2 (أول occurrence)
explode(",", "a,b,c");           // ["a", "b", "c"]
implode("-", ["a", "b", "c"]);   // "a-b-c"
number_format(1234.567, 2);      // "1,234.57"
sprintf("Name: %s, Age: %d", "Ahmed", 25);  // "Name: Ahmed, Age: 25"

// === Heredoc (نصوص طويلة) ===
$html = <<<HTML
<div class="card">
    <h2>$name</h2>
    <p>Some text</p>
</div>
HTML;

// === Nowdoc (نص عادي بدون تفسير) ===
$text = <<<'TEXT'
Hello $name  // لن يُفسر
TEXT;
?>
```

---

## 10. Functions

```php
<?php
// === وظيفة بسيطة ===
function sayHello($name) {
    return "Hello, $name";
}
echo sayHello("Ahmed");  // "Hello, Ahmed"

// === Default Parameters ===
function greet($name, $greeting = "Hello") {
    return "$greeting, $name";
}
echo greet("Ali");           // "Hello, Ali"
echo greet("Ali", "Hi");     // "Hi, Ali"

// === Type Hinting ===
function add(int $a, int $b): int {
    return $a + $b;
}

// === Nullable ===
function findUser(?int $id): ?string {
    // يُرجع string أو null
    if ($id === null) return null;
    return "User_$id";
}

// === Union Types (PHP 8+) ===
function process(int|string $input): int|string {
    return $input;
}

// === Passed by Reference ===
function increment(&$num) {
    $num++;
}
$x = 5;
increment($x);
echo $x;  // 6

// === Named Arguments (PHP 8+) ⭐ ===
function createUser(string $name, int $age, string $role = "user") {
    return compact('name', 'age', 'role');
}
createUser(age: 25, name: "Ahmed");  // ترتيب أي واحد

// === Spread Operator ===
function sum(...$numbers) {
    return array_sum($numbers);
}
echo sum(1, 2, 3, 4);  // 10

$arr = [1, 2, 3];
echo sum(...$arr);      // 6

// === Arrow Functions (PHP 7.4+) ===
$double = fn($x) => $x * 2;
echo $double(5);  // 10

// ملاحظة: Arrow function يرث المتغيرات من الـ scope الأب تلقائياً
$factor = 3;
$multiply = fn($x) => $x * $factor;  // يعمل بدون use

// === Anonymous Functions (Closures) ===
$greet = function($name) use ($factor) {
    return "Hello $name, factor: $factor";
};

// === Callback Functions ⭐ ===
$numbers = [1, 2, 3, 4, 5];
$evens = array_filter($numbers, fn($n) => $n % 2 === 0);
$doubled = array_map(fn($n) => $n * 2, $numbers);

// === compact() ⭐ مفيد جداً ===
$name = "Ahmed";
$age = 25;
$data = compact('name', 'age');  // ["name" => "Ahmed", "age" => 25]

// === extract() (عكس compact) ===
$arr = ["name" => "Sara", "age" => 22];
extract($arr);  // ينشئ $name = "Sara", $age = 22

// === Static variables ===
function counter() {
    static $count = 0;
    return ++$count;
}
echo counter(); // 1
echo counter(); // 2
echo counter(); // 3
?>
```

---

## 11. Superglobals ⭐

```php
<?php
// === $_GET (من URL) ===
// URL: page.php?name=Ahmed&age=25
$name = $_GET['name'] ?? 'default';
$age = intval($_GET['age'] ?? 0);

// === $_POST (من form) ===
// <form method="POST">
//   <input name="username">
//   <input name="password" type="password">
// </form>
$username = $_POST['username'] ?? '';
$password = $_POST['password'] ?? '';

// === $_REQUEST (GET + POST + COOKIE) - تجنبه للأمان ===

// === $_SERVER ⭐ ===
$_SERVER['REQUEST_METHOD'];     // "GET" أو "POST"
$_SERVER['SERVER_NAME'];        // "localhost"
$_SERVER['REQUEST_URI'];        // "/page.php?id=1"
$_SERVER['HTTP_HOST'];          // "localhost:8000"
$_SERVER['DOCUMENT_ROOT'];      // مسار المجلد الجذر
$_SERVER['PHP_SELF'];           // "/page.php"
$_SERVER['REMOTE_ADDR'];        // IP المستخدم
$_SERVER['HTTP_USER_AGENT'];    // معلومات المتصفح

// === $_FILES (رفع ملفات) ===
// <input type="file" name="avatar">
$file = $_FILES['avatar'];
$file['name'];      // اسم الملف
$file['tmp_name'];  // المسار المؤقت
$file['size'];      // الحجم بالبايت
$file['error'];     // كود الخطأ
move_uploaded_file($file['tmp_name'], "uploads/" . $file['name']);

// === $_SESSION ===
session_start();
$_SESSION['user_id'] = 42;
$_SESSION['username'] = "Ahmed";
// في صفحة أخرى:
echo $_SESSION['username'];  // "Ahmed"
session_destroy();           // حذف الجلسة
unset($_SESSION['user_id']); // حذف متغير واحد

// === $_COOKIE ===
setcookie("theme", "dark", time() + 3600, "/");  // تعيين
$theme = $_COOKIE['theme'] ?? 'light';            // قراءة

// === $GLOBALS ===
$x = 10;
function getGlobal() {
    return $GLOBALS['x'];
}
?>
```

---

## 12. Forms مثال عملي

```php
<?php
// process.php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $name = htmlspecialchars(trim($_POST['name'] ?? ''));
    $email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);
    $age = filter_input(INPUT_POST, 'age', FILTER_VALIDATE_INT, [
        "options" => ["min_range" => 1, "max_range" => 120]
    ]);

    $errors = [];
    if (empty($name)) $errors[] = "Name is required";
    if ($email === false) $errors[] = "Invalid email";
    if ($age === false) $errors[] = "Age must be 1-120";

    if (empty($errors)) {
        // حفظ في DB
        echo "Success! Welcome $name";
    } else {
        foreach ($errors as $error) {
            echo "<p style='color:red'>$error</p>";
        }
    }
}
?>
```

**نقاط أمان:**
- `htmlspecialchars()` → حماية من XSS
- `filter_input()` → تنظيف البيانات
- `trim()` → إزالة المسافات
- تحقق دائماً من `REQUEST_METHOD`

---

## 13. Include / Require

```php
<?php
// include → لو الملف مش موجود → warning ويكمل
// require → لو الملف مش موجود → fatal error ويوقف
// include_once / require_once → يتأكد إنه مُضمّم مرة واحدة فقط

require_once 'config.php';
require_once 'database.php';
require_once 'functions.php';

// ملف config.php
<?php
define('DB_HOST', 'localhost');
define('DB_NAME', 'myapp');
define('DB_USER', 'root');
define('DB_PASS', '');
?>
```

---

## 14. OOP - البرمجة كائنية التوجه ⭐

```php
<?php
// === Class و Property و Method ===
class User {
    // Properties
    public string $name;
    private int $age;
    protected string $email;

    // Constructor
    public function __construct(string $name, int $age, string $email) {
        $this->name = $name;
        $this->age = $age;
        $this->email = $email;
    }

    // Getter
    public function getAge(): int {
        return $this->age;
    }

    // Setter مع validation
    public function setAge(int $age): void {
        if ($age >= 0 && $age <= 150) {
            $this->age = $age;
        }
    }

    // Method
    public function greet(): string {
        return "Hello, I'm {$this->name}, age {$this->age}";
    }

    // Static method
    public static function createFromArray(array $data): self {
        return new self($data['name'], $data['age'], $data['email']);
    }
}

// === الاستخدام ===
$user = new User("Ahmed", 25, "ahmed@mail.com");
echo $user->name;           // "Ahmed" (public)
// echo $user->age;         // ❌ Error (private)
echo $user->getAge();       // 25 (عبر getter)
echo $user->greet();

// Static
$user2 = User::createFromArray(["name" => "Sara", "age" => 22, "email" => "sara@mail.com"]);

// === Inheritance (وراثة) ===
class Admin extends User {
    private string $role = "admin";

    public function getRole(): string {
        return $this->role;
    }

    // Override
    public function greet(): string {
        return "Admin {$this->name} says hello!";
    }
}

$admin = new Admin("Ali", 30, "ali@mail.com");
echo $admin->greet();       // "Admin Ali says hello!"

// === Interfaces ===
interface Loggable {
    public function log(string $message): void;
}

interface Serializable {
    public function toArray(): array;
}

class Product implements Loggable, Serializable {
    public function log(string $message): void {
        error_log("[Product] $message");
    }

    public function toArray(): array {
        return ['class' => 'Product'];
    }
}

// === Abstract Classes ===
abstract class Animal {
    abstract public function makeSound(): string;

    public function sleep(): string {
        return "Zzz...";
    }
}

class Dog extends Animal {
    public function makeSound(): string {
        return "Woof!";
    }
}

$dog = new Dog();
echo $dog->makeSound();  // "Woof!"
echo $dog->sleep();      // "Zzz..."

// === Traits ===
trait Timestampable {
    public function getCreatedAt(): string {
        return date('Y-m-d H:i:s');
    }
}

trait SoftDelete {
    protected bool $isDeleted = false;

    public function softDelete(): void {
        $this->isDeleted = true;
    }
}

class Post {
    use Timestampable, SoftDelete;
}

$post = new Post();
echo $post->getCreatedAt();

// === Constructor Promotion (PHP 8+) ⭐ ===
class SimpleUser {
    public function __construct(
        public string $name,
        public int $age,
        private string $email
    ) {}
}
// اختصر 10 أسطر في 4!

$simple = new SimpleUser("Ahmed", 25, "ahmed@mail.com");
echo $simple->name;  // "Ahmed"

// === Accessors (PHP 8.4+) ===
class ModernUser {
    public function __construct(
        private string $name = 'Guest',
        private int $age = 0
    ) {}

    // Virtual property (getter)
    public function getName(): string {
        return strtoupper($this->name);
    }
}

// === Enum (PHP 8.1+) ⭐ ===
enum Status: string {
    case Active = 'active';
    case Inactive = 'inactive';
    case Pending = 'pending';

    public function label(): string {
        return match($this) {
            self::Active => 'مفعل',
            self::Inactive => 'معطل',
            self::Pending => 'معلق',
        };
    }
}

$status = Status::Active;
echo $status->value;   // "active"
echo $status->label(); // "مفعل"

// === instanceof ===
if ($admin instanceof User) {
    echo "Yes, Admin is a User";
}

// === Magic Methods ===
class Magic {
    public function __toString(): string {
        return "I'm a magic object";
    }

    public function __get($name) {
        return "Property $name doesn't exist";
    }

    public function __set($name, $value) {
        // dynamic property handling
    }

    public function __call($name, $args) {
        return "Method $name doesn't exist";
    }

    public static function __callStatic($name, $args) {
        return "Static method $name doesn't exist";
    }
}
?>
```

---

## 15. Database مع PDO ⭐⭐

```php
<?php
class Database {
    private static ?PDO $instance = null;

    public static function getConnection(): PDO {
        if (self::$instance === null) {
            $dsn = "mysql:host=" . DB_HOST . ";dbname=" . DB_NAME . ";charset=utf8mb4";
            self::$instance = new PDO($dsn, DB_USER, DB_PASS, [
                PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::ATTR_EMULATE_PREPARES   => false,
            ]);
        }
        return self::$instance;
    }
}

$db = Database::getConnection();

// === INSERT ===
$stmt = $db->prepare("INSERT INTO users (name, email, age) VALUES (?, ?, ?)");
$stmt->execute(["Ahmed", "ahmed@mail.com", 25]);
$lastId = $db->lastInsertId();

// === Named Parameters ===
$stmt = $db->prepare("INSERT INTO users (name, email) VALUES (:name, :email)");
$stmt->execute([
    ':name'  => "Sara",
    ':email' => "sara@mail.com"
]);

// === SELECT ===
$stmt = $db->prepare("SELECT * FROM users WHERE age > ? AND status = ?");
$stmt->execute([18, 'active']);

// جلب كل النتائج
$users = $stmt->fetchAll();        // array of arrays

// جلب صف واحد
$user = $stmt->fetch();            // single array

// جلب كأ objetos
$users = $stmt->fetchAll(PDO::FETCH_OBJ);

// جلب كـ class
$users = $stmt->fetchAll(PDO::FETCH_CLASS, User::class);

// جلب column واحد
$names = $db->query("SELECT name FROM users")->fetchAll(PDO::FETCH_COLUMN);

// === UPDATE ===
$stmt = $db->prepare("UPDATE users SET name = ?, age = ? WHERE id = ?");
$stmt->execute(["Ali", 26, 1]);
echo $stmt->rowCount();  // عدد الصفوف المتأثرة

// === DELETE ===
$stmt = $db->prepare("DELETE FROM users WHERE id = ?");
$stmt->execute([1]);

// === Transactions ⭐ ===
try {
    $db->beginTransaction();

    $db->prepare("UPDATE accounts SET balance = balance - ? WHERE id = ?")->execute([100, 1]);
    $db->prepare("UPDATE accounts SET balance = balance + ? WHERE id = ?")->execute([100, 2]);

    $db->commit();
} catch (Exception $e) {
    $db->rollBack();
    error_log("Transaction failed: " . $e->getMessage());
}

// === LIKE مع PDO ===
$stmt = $db->prepare("SELECT * FROM users WHERE name LIKE ?");
$stmt->execute(["%ahm%"]);

// === IN clause (مش مباشر) ===
$ids = [1, 2, 3];
$placeholders = implode(',', array_fill(0, count($ids), '?'));
$stmt = $db->prepare("SELECT * FROM users WHERE id IN ($placeholders)");
$stmt->execute($ids);
?>
```

---

## 16. Error Handling

```php
<?php
// === try-catch-finally ===
try {
    $db = new PDO(...);
    $stmt = $db->prepare("SELECT * FROM non_existent_table");
    $stmt->execute();
} catch (PDOException $e) {
    error_log("DB Error: " . $e->getMessage());
    echo "Something went wrong";
} finally {
    // يتنفذ دائماً (سواء نجح أو فشل)
    echo "Done";
}

// === Multiple catches ===
try {
    // ...
} catch (PDOException $e) {
    // database error
} catch (InvalidArgumentException $e) {
    // invalid argument
} catch (Throwable $e) {
    // أي خطأ (Exception + Error)
}

// === Throw ===
function divide(float $a, float $b): float {
    if ($b === 0.0) {
        throw new InvalidArgumentException("Cannot divide by zero");
    }
    return $a / $b;
}

// === Custom Exception ===
class ValidationException extends Exception {
    private array $errors;

    public function __construct(array $errors) {
        $this->errors = $errors;
        parent::__construct("Validation failed");
    }

    public function getErrors(): array {
        return $this->errors;
    }
}

throw new ValidationException(["name" => "Required", "email" => "Invalid"]);
?>
```

---

## 17. PHP 8+ Features ⭐

```php
<?php
// === Named Arguments ===
function createUser(string $name, int $age, string $role = 'user', bool $active = true) {}
createUser(name: "Ahmed", age: 25, active: false);

// === Match Expression ===
$result = match($status) {
    'active' => 'Green',
    'pending' => 'Yellow',
    'blocked' => 'Red',
    default => 'Gray'
};

// === Null Safe Operator ===
$country = $user?->getAddress()?->getCountry();  // يرجع null لو أي خطوة null
// بدل: if ($user && $user->getAddress() && $user->getAddress()->getCountry())

// === Constructor Promotion ===
class Point {
    public function __construct(
        public float $x,
        public float $y,
        public readonly float $z,  // PHP 8.1 readonly
    ) {}
}

// === Intersection Types (PHP 8.1) ===
function process(Iterator&Countable $collection) {}

// === Never return type (PHP 8.1) ===
function throwError(string $msg): never {
    throw new Exception($msg);
}

// === Fiber (PHP 8.1) ===
$fiber = new Fiber(function(): void {
    $value = Fiber::suspend('fiber started');
    echo "Got: $value";
});
$result = $fiber->start();    // "fiber started"
$fiber->resume('hello');      // "Got: hello"

// === Readonly Classes (PHP 8.2) ===
readonly class Config {
    public function __construct(
        public string $dbHost,
        public string $dbName,
    ) {}
}

// === Enum with methods (PHP 8.1) ===
enum Color: string {
    case Red = '#FF0000';
    case Green = '#00FF00';

    public static function fromRGB(int $r, int $g, int $b): self {
        return match(true) {
            $r > 200 => self::Red,
            $g > 200 => self::Green,
            default => self::Green,
        };
    }
}

// === First-class callable syntax (PHP 8.1) ===
$users = array_filter($users, $validator->isValid(...));
// بدل: $users = array_filter($users, fn($u) => $validator->isValid($u))

// === str_contains, str_starts_with, str_ends_with (PHP 8) ===
str_contains("Hello World", "World");      // true
str_starts_with("Hello World", "Hello");   // true
str_ends_with("Hello World", "World");     // true
?>
```

---

## 18. مفاهيم مهمة متنوعة

```php
<?php
// === Output Buffering ===
ob_start();
echo "This is buffered";
$content = ob_get_clean();  // "This is buffered"

// === Regular Expressions ===
preg_match('/^[\w.-]+@[\w.-]+\.\w+$/', $email);        // validate email
preg_replace('/\s+/', ' ', '  too   many   spaces  '); // " too many spaces "
preg_match_all('/\d+/', 'abc123def456', $matches);     // ["123", "456"]

// === Date & Time ===
$now = new DateTime();
echo $now->format('Y-m-d H:i:s');          // "2025-01-15 14:30:00"
$now->modify('+1 day');
$now->modify('+1 month');

// أو procedural
echo date('Y-m-d');                         // "2025-01-15"
echo strtotime('+1 week');                   // timestamp
echo date('d/M/Y', strtotime('next friday'));

// === JSON ===
$data = ['name' => 'Ahmed', 'age' => 25];
$json = json_encode($data, JSON_PRETTY_PRINT);
$decoded = json_decode($json, true);  // true = array, false = object
$jsonError = json_last_error_msg();

// === File Handling ===
$content = file_get_contents('data.json');
file_put_contents('data.json', $newContent);

$lines = file('log.txt', FILE_IGNORE_NEW_LINES);
$file = fopen('data.txt', 'r');
while ($line = fgets($file)) {
    echo $line;
}
fclose($file);

// === Directory ===
$files = scandir('/path');           // يتضمن . و ..
$files = glob('*.php');              // كل ملفات PHP
$files = glob('src/**/*.php');       // recursive

// === Type Juggling (تحويل تلقائي) ===
echo 10 + "5";        // 15 (string يتحول لـ int)
echo "10" + "5";      // 15
echo 5 + "5 cats";    // 10
echo "cats" + 5;      // 5 (warning في PHP 8)

// === Type Casting (تحويل يدوي) ===
(int) "42";           // 42
(float) "3.14";       // 3.14
(string) 42;          // "42"
(bool) 1;             // true
(array) "hello";      // ["hello"]
(object) ['a' => 1];  // stdClass object

// === PHP built-in server ===
// terminal: php -S localhost:8000
// terminal: php -S localhost:8000 router.php
?>
```

---

## 19. Composer (مدير الحزم)

```bash
# تثبيت مشروع جديد
composer init

# إضافة مكتبة
composer require monolog/monolog
composer require --dev phpunit/phpunit

# تحديث
composer update

# autoload
composer dump-autoload
```

```php
<?php
// استخدام مكتبة بعد composer require
require_once 'vendor/autoload.php';

use Monolog\Logger;
use Monolog\Handler\StreamHandler;

$log = new Logger('app');
$log->pushHandler(new StreamHandler('app.log', Logger::DEBUG));
$log->info('User logged in', ['user_id' => 42]);
?>
```

---

## 20. Composer autoload للملفات الخاصة بك

```json
// composer.json
{
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```

```
src/
├── Controllers/
│   └── UserController.php
├── Models/
│   └── User.php
└── Services/
    └── AuthService.php
```

```php
<?php
// src/Models/User.php
namespace App\Models;

class User {
    public function __construct(
        public string $name,
        public string $email
    ) {}
}

// src/Controllers/UserController.php
namespace App\Controllers;

use App\Models\User;

class UserController {
    public function show(int $id): User {
        // fetch from DB
        return new User("Ahmed", "ahmed@mail.com");
    }
}

// index.php
require_once 'vendor/autoload.php';

use App\Controllers\UserController;

$controller = new UserController();
$user = $controller->show(1);
echo $user->name;
?>
```

---

## 🗺️ خريطة طريق المراجعة التالية

| المرحلة | الموضوع | المدة |
|--------|---------|-------|
| ✅ اليوم | Basics → OOP → PDO | تم |
| 🔜 غداً | Build small CRUD app | يوم |
| 🔜 بعد غد | Laravel Basics | يوم |
| 🔜 الأسبوع القادم | Laravel Advanced (Eloquent, Middleware, Auth) | 3-4 أيام |

---

## 💡 نصائح سريعة

1. **استخدم دائماً `===`** بدل `==`
2. **استخدم `match`** بدل `switch` في PHP 8+
3. **استخدم `??` (null coalescing)** بدل `isset() ? ... : ...`
4. **استخدم PDO** بدل mysqli
5. **استخدم `filter_input`** بدل الوصول المباشر لـ `$_POST`
6. **استخدم `htmlspecialchars`** لكل output من المستخدم
7. **استخدم `readonly`** لكل property ما يتغيرش
8. **استخدم Constructor Promotion** لتقليل الكود
9. **Type hints** لكل function و property
10. ** Composer + PSR-4** لأي مشروع أكبر من ملف واحد

---

ده مراجعة مكثفة شملت كل حاجة أساسية في PHP.
