# argmini

![argmini banner](assets/banner.svg)

[English](README.md) | [العربية](README.ar.md)

محلل صغير وواضح لوسائط سطر الأوامر (CLI) لمكتبات وتطبيقات **Blood** (`.blood`).

## لماذا يساعد مطوري Blood؟

توفر Blood الدالة `std.os.args()` (قيم `Vec<str>` خام)، لكن لا يوجد محلل وسائط مدمج. يحوّل `argmini` الوسائط الخام إلى رايات (flags) وقيم ووسائط موضعية (positionals) دون كتابة حلقات يدوية، ودون مشكلة "القيمة الجشعة" الشائعة في `--verbose file.txt`.

- دوال نقية: سهلة الاختبار، ولا تحتاج إلى FFI أو host
- يعمل مع مخرجات `std.os.args()` (`args.view_of()`)
- يدعم `--flag` و`-f` و`--key=value` و`--key value` / `-k value` المعلنة، والوسائط الموضعية، و`--`

## التثبيت

من مجلد مشروع Blood لديك:

```sh
blood pkg add github:ZICKOr/argmini-blood@v0.2.0 --name argmini
blood pkg lock
```

ثم استخدمه عبر `argmini.parse(...)`. الخيار `--name argmini` مطلوب لأن اسم المستودع يحتوي على شرطة.

أو أضفه يدوياً إلى `package.blood`:

```blood
deps: [
    Dep {
        name: "argmini"
        source: .Git {
            url: "https://github.com/ZICKOr/argmini-blood.git"
            tag: "v0.2.0"
        }
    }
]
```

## محللان

### 1. `parse(args)` — رايات منطقية + `--key=value`

```blood
let p = argmini.parse(args.view_of())
// --verbose file.txt  =>  opts has "verbose", pos = ["file.txt"]
// --count=3           =>  flags["count"] = "3"
```

### 2. `parse_with_values(args, value_keys)` — خيارات قيم معلنة

```blood
let p = argmini.parse_with_values(args.view_of(), ["name", "count"])
// --name Zinzi --verbose file.txt  =>  flags["name"] = "Zinzi", opts has "verbose", pos = ["file.txt"]
// -n Zinzi -v file.txt            =>  flags["n"] = "Zinzi", opts has "v", pos = ["file.txt"]
// --name=Zinzi                    =>  flags["name"] = "Zinzi"
```

قيم `value_keys` هي أسماء عادية بدون شرطات بادئة. تبقى الرايات غير المعروفة مثل `--flag` / `-f` رايات منطقية، لذلك لا تُستهلك الوسائط الموضعية بعدها أبداً.

## API

```blood
pub struct Parsed {
    pub pos: Vec<str>             // positional args
    pub flags: std.Map<str, str>  // options that take values
    pub opts: std.Set<str>        // boolean flags
}

pub fn parse(args: [str]) -> Parsed
pub fn parse_with_values(args: [str], value_keys: [str]) -> Parsed
pub fn has(p: Parsed, name: str) -> bool        // present as flag or option
pub fn get(p: Parsed, name: str) -> Option<str> // value for an option
```

## مثال

```blood
namespace demo

fn main() needs { std.sys.Env, std.sys.Stdio } fails { std.sys.IoError } {
    let args = std.os.args()
    let p = argmini.parse_with_values(args.view_of(), ["name"])

    let name = argmini.get(p, "name") ?? "world"
    let verbose = argmini.has(p, "verbose")
    let file = if p.pos.len() > 0 { p.pos[0] } else { "(none)" }

    let out = "hello, $name\n"
    if verbose {
        out.push("file: ")
        out.push(file)
        out.push("\n")
    }
    std.sys.Stdio.write_out(out)?
}
```

التشغيل:

```sh
blood run -- --name Zinzi --verbose file.txt
# hello, Zinzi
# file: file.txt
```

## القواعد

- `--` ينهي تحليل الخيارات؛ كل ما بعده يُعامل كوسيط موضعي (بما في ذلك `--not-a-flag`)
- `-` وحدها وسيط موضعي (مثل stdin)
- `--key=` يعيّن قيمة فارغة
- الخيار المعلن الذي يحتاج قيمة ولا توجد قيمة بعده يُسجّل في `opts` (لذا `has` تساوي true و`get` تعيد `.None`) بدلاً من استهلاك الراية التالية
- القيمة التي تبدأ بـ `-` يجب أن تستخدم صيغة `--key=value` (مثال: `--count=-5`)

## التطوير والاختبار

```sh
blood test --engine vm
blood check
blood lint
```

## الحدود (صغير بطبيعته)

- لا تجميع للرايات القصيرة (`-abc`) ولا صيغة `-k=value`
- لا أسماء مستعارة تلقائية (`-n` و`--name` مفتاحان منفصلان)
- لا تحليل أنواع، ولا خيارات إلزامية، ولا توليد help/usage، ولا أوامر فرعية
