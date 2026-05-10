# Interview questions

## technical, high-level

How do you handle the diversity of patterns within the JS ecosystem? _maybe follow-up:_ What are some good solutions or patterns you have used that worked for you?
What's your thoughts on JS itself and it's current direction?

## execution and team work

Have you worked with designers? what were some highlights there?
We all know it's very hard to give estimates, how to do you approach that? what's your attitude?
What is a big mistake in product process you've seen or committed yourself?
Your favorite meeting and why?
Tell me a good idea for a project that your company should take on, but will not. Explain from both sides, even if they are wrong.
Walk me through a project you enjoyed start to finish. Explain design decisions (why x and not y?)

# code review

- https://www.michaelagreiler.com/respectful-constructive-code-review-feedback/
- https://phauer.com/2018/code-review-guidelines/
- https://mtlynch.io/code-review-love/

## salary converter (year / month / hour)

```js
new Array(130).fill(0).map((x, i) => (i+4) * 5000).map(year => ({ year, hour: (year/1920.1755589082431).toFixed(0), month: (year/12).toFixed(0) }))
```
