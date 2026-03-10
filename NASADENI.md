# Jak mít To-Do aplikaci stále na webu

Aplikace je jen statické HTML/CSS/JS, takže ji můžeš zdarma nasadit na libovolný hosting. Úkoly se ukládají v prohlížeči (localStorage) – každý počítač/telefon má svůj vlastní seznam.

---

## 1. GitHub Pages (zdarma, stále dostupné)

1. Vytvoř účet na [github.com](https://github.com), pokud ho nemáš.
2. Vytvoř nový repozitář (např. `todo-list`).
3. Nahraj do repozitáře soubory: **index.html** (a volitelně todo.html).
4. V repozitáři: **Settings** → **Pages** → u „Source“ zvol **Deploy from a branch**.
5. Branch: **main**, složka: **/ (root)** → Save.
6. Za chvíli bude aplikace na adrese:  
   `https://<tvoje-uzivatelske-jmeno>.github.io/todo-list/`

---

## 2. Netlify Drop (nejrychlejší – bez účtu na GitHub)

1. Otevři [app.netlify.com/drop](https://app.netlify.com/drop).
2. Přetáhni složku s **index.html** (nebo celý projekt) do okna prohlížeče.
3. Netlify ti hned vygeneruje odkaz typu `https://náhodný-název.netlify.app`.  
   Účet můžeš založit později, aby sis odkaz mohl pojmenovat (např. `muj-todo.netlify.app`).

---

## 3. Vercel

1. Jdi na [vercel.com](https://vercel.com) a přihlas se (např. přes GitHub).
2. **Add New** → **Project** → importuj repozitář s projektem (nebo nahraj složku).
3. Deploy – dostaneš odkaz typu `https://tvuj-projekt.vercel.app`.

---

Po nasazení bude aplikace dostupná 24/7 na dané adrese. Úkoly zůstávají v zařízení, na kterém stránku otevřeš (různé počítače/telefony = různé seznamy).
