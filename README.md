<p align="center">
  <img src="./street.svg" width="100%" alt="An evening street with four lit buildings: CoinTizim, teaches.uz, SpeedTyper and xcoder. At the far edge stands one dark house.">
</p>

**Salom, I'm Ozodbek.** I teach programming at Sensorika Academy in Navoi, Uzbekistan. More than 1,000 students so far. When the lessons end, I build things.

This profile is a street, and every house on it is something I made. Take a walk. **The last house has its lights off**, and you'll find out why when you get there.

<br>

## 18:00 · The main street

The shops are open. Go in and touch everything.

| House | What happens inside |
|:--|:--|
| 🪙&nbsp;**[CoinTizim](https://cointizim.uz)** | Students earn coins for homework, olympiads and code, then spend them on real things in their learning centre's shop. A book. Headphones. A hoodie. |
| 🏫&nbsp;**[teaches.uz](https://teaches.uz)** | Runs a whole learning centre: timetable, payments, leads, homework, and an app for parents. |
| ⌨️&nbsp;**[SpeedTyper](https://speedtyper.uz)** | Typing tests in Uzbek, Russian and English, plus live races for up to 200 people. [The code is open](https://github.com/ozodbekyusupoff/speedtyper). |
| 💻&nbsp;**[xcoder](https://ozodbeksobirjonovich.uz/loyihalar/xcoder/)** | HTML, CSS, JavaScript and Python lessons where you run the code right on the page. |

> **Quick stop:** SpeedTyper's daily goal is 40 words per minute. [Can you do it?](https://speedtyper.uz) The street will wait.

<br>

## 20:00 · The workshop

This is where I make tools for other developers. Two are on the bench.

**[Comet](https://github.com/ozodbekyusupoff/cometframework)** is a web framework with no build step. One script tag, about 28 KB gzipped, and this already works:

```html
<div c-data="{ name: 'World', count: 0 }">
  <input c-model="name">
  <h2>Hello, {{ name }}!</h2>
  <button @click="count++">Clicked {{ count }} times</button>
</div>
```

**[nicebot](https://github.com/ozodbekyusupoff/nicebot)** is a Python library for Telegram bots. You ask a question and get the answer on the same line, with no state machine:

```python
@bot.command("start")
async def start(ctx: Context):
    name = await ctx.ask("What's your name?")
    age = await ctx.ask("How old are you?", int)   # not a number? it asks again
    await ctx.reply(f"Hi {name}, {age} is a great age to start coding.")
```

Docs: [Comet](https://ozodbekyusupoff.github.io/cometframework/) · [nicebot](https://ozodbekyusupoff.github.io/nicebot/)

<br>

## 22:00 · The house I built three times

One teacher, a room full of computers, and everyone's screen in one place. I liked this problem so much that I solved it three times, in three different stacks:

| Attempt | Built with | How the computers find each other |
|:--|:--|:--|
| **[Nazar](https://github.com/ozodbekyusupoff/nazar)** | C++17, Qt 6 | One class key |
| **[SmartEYE](https://github.com/ozodbekyusupoff/smarteye)** | Go, a single `.exe` | A network code |
| **[BeeShell](https://github.com/ozodbekyusupoff/beeshell)** | Flutter, with a C++ service | A shared key file |

None of them make you type in IP addresses. If you want to compare three languages on the same job, start here.

<br>

## 00:00 · Windows still lit

Everyone else is asleep. Knock on any door.

<details>
<summary>🎬 <b>A bot that dubs videos into Uzbek</b></summary>
<br>

**[AIDub](https://github.com/ozodbekyusupoff/aidub)** takes a YouTube link or a video file and sends it back speaking Uzbek. It works out who is talking and gives men a male voice and women a female one. No GPU needed.
</details>

<details>
<summary>🧠 <b>A code editor, because why not</b></summary>
<br>

**[SmartIDE](https://github.com/ozodbekyusupoff/smartide)** is a Windows editor written in Flutter: 35+ languages, VS Code shortcuts, a real terminal, and F5 to run.
</details>

<details>
<summary>🗄️ <b>Database apps without writing the app</b></summary>
<br>

**[QVisualDB](https://github.com/ozodbekyusupoff/MVisualDB)** lets you draw tables and forms, and it handles the SQLite underneath. Built with Python and Qt.
</details>

<details>
<summary>📵 <b>Two programs that say "not now"</b></summary>
<br>

**[MobiControl](https://github.com/ozodbekyusupoff/mobicontrol)** opens your chosen Android apps only at the hours you set. **[LessonMode](https://github.com/ozodbekyusupoff/lessonmode)** does the same for a classroom: social networks and 120+ AI sites stay closed until the teacher gives a code.
</details>

<details>
<summary>🔬 <b>The experiment that doesn't work yet</b></summary>
<br>

**[UniMac](https://github.com/ozodbekyusupoff/unimac)** is a Rust attempt to start macOS on an ordinary PC from one USB drive. Today it checks the hardware, makes the drive, and gets the kernel to start and then stop. It can't install macOS. That's what makes it interesting.
</details>

<br>

## What's in my backpack

<p>
  <img src="https://skillicons.dev/icons?i=js,ts,react,nextjs,svelte,flutter,py,rust,go,cpp,cs,qt,sqlite,postgres,mysql,firebase,supabase&perline=9" alt="JavaScript, TypeScript, React, Next.js, Svelte, Flutter, Python, Rust, Go, C++, C#, Qt, SQLite, PostgreSQL, MySQL, Firebase, Supabase">
</p>

I started in 2019, teaching myself in the evenings. In December 2021 I walked into Sensorika Academy for an interview and a trial lesson, and stayed to teach.

<br>

<p align="center">
  <img src="./last-house.svg" width="100%" alt="A dark house at the end of the street. Someone walks up and the lights come on. The sign reads: your idea?">
</p>

This one is empty because it's waiting for the next idea. It could be yours: a product, a classroom problem, a strange experiment.

**[Telegram](https://t.me/ozodbekyusupoff)** · **[Instagram](https://instagram.com/ozodyusupoff)** · **[My street in daylight](https://ozodbeksobirjonovich.uz)**

You walked the whole street, so here's the password: send me the word **`chiroq`** on Telegram. It means "light" in Uzbek, and I'll know you made it to the end.
