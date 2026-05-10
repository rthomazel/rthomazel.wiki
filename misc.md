<!-- misc: short notes, insights, one-liners. permanent home for things that do not warrant their own page. -->

In posts talking about how someone made something fast, I see the same idea repeat time after time: it has linear time complexity, has great cache locality, and saturates all available processors.

## cool thoughts / articles / ideas

https://stopa.io

when doing complex stuff, find the simplest code that works and build from there

---

# Cookie cliker

```js
// node
prestigeLvls = Math.cbrt((allTimeCookies + popingWrinklers + sellingBuildings + difference) * 10 ** 18 /* 18 for quintilion cookies*/)/10000
```

```js
// load cookie monster into cookie clicker
Game.LoadMod('https://cookiemonsterteam.github.io/CookieMonster/dist/CookieMonster.js');
```

---

# linux importing pfx windows key files

```bash
IN=path/to/pfx
openssl pkcs12 -in "$IN" -legacy -nocerts -nodes -out out-filename.key
openssl pkcs12 -in "$IN" -legacy -clcerts -nokeys -out out-filename.cer
```

files will be in $PWD
store in `/etc/ssl`
cert and pem might be the same thing
