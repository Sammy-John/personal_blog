# Every Project Is a Data Problem  
*(Local Storage Is How We Pretend It Isn’t)*

Every project starts the same way.

You have an idea.  
Usually a UI idea.

A screen. A flow. A button that does something useful.  
Data is just… there in the background. Placeholder stuff. We’ll deal with it later.

Later is future-you’s problem.

---

At the start, everything is optimistic.

You hardcode a few values.  
Maybe a JSON file.  
Maybe you don’t even call it “data” yet — it’s just state.

Then comes the first upgrade:  
**local storage.**

Suddenly things persist.  
Refresh the page? Still there.  
Close the tab? Still there.

It feels like progress.  
It *is* progress.

And for a while, it works so well that you start to believe the lie.

---

Local storage feels like a database if you don’t look too closely.

You can save things.  
You can read them back.  
You can even squint and pretend it’s structured.

It lets you keep moving without having to answer uncomfortable questions like:

- what happens if this changes?
- what if there are two users?
- what if this data is wrong?

Local storage is very good at letting you avoid thinking.

Which, early on, is exactly what you want.

---

The problem is that projects don’t stay early for very long.

You add “just one more feature”.  
You rename a field.  
You decide this thing should actually be optional now.

Nothing explodes immediately.

Instead, weirdness creeps in.

Old data doesn’t quite match new expectations.  
You add defensive checks.  
Then more defensive checks.

At some point you’re not building features anymore — you’re negotiating with past decisions you barely remember making.

That’s when it hits you:

This isn’t a UI problem.  
This isn’t even a logic problem.

**This is a data problem.**

---

The funny thing is, databases don’t suddenly appear because you *want* them.

They show up because your project quietly crossed a line.

Maybe you want:

- data to live longer than the browser
- data to exist in more than one place
- data you can trust without wrapping everything in  
  `if (value && value !== "undefined")`

The moment you care about any of that, the tone changes.

Suddenly you’re not just storing data — you’re making promises.

---

This is usually where people say:  
“Time to pick a database.”

But that’s not really what’s happening.

What’s actually happening is this:  
you’ve realised the data matters now.

It has a shape.  
It has rules.  
It has consequences if you get it wrong.

The database is just the thing that forces you to admit that.

---

Looking back, every side project I’ve worked on followed the same arc.

Start light.  
Avoid commitment.  
Use local storage to buy time.

Then slowly realise that time isn’t free.

The more the project grows, the more the data hardens.  
Assumptions stop being flexible.  
“Temporary” decisions start acting permanent.

At that point, the database doesn’t feel like overkill anymore.  
It feels like gravity.

---

What’s interesting is that none of this feels dramatic when you’re in it.

There’s no big “aha” moment.  
Just a gradual sense that things are harder than they should be.

You’re writing more code to protect yourself from your own data.  
You’re scared to change things because you don’t trust what already exists.  
You start testing features by deleting everything and starting fresh.

That’s not a tooling issue.  
That’s a relationship issue.

---

Local storage isn’t bad.  
I still use it all the time.

It’s great for:

- prototypes
- experiments
- ideas you’re not sure deserve to live yet

It lets you move fast without asking for permission.

The trick is knowing what it is:  
**a delay mechanism.**

Local storage doesn’t solve the data problem.  
It postpones it.

And honestly, that’s fine — as long as you know you’re doing it.

---

These days, when I start something new, I try not to ask:  
“What database should I use?”

I ask:  
“How long do I expect this data to matter?”

If the answer is “not long”, I cheat happily.  
Local storage. JSON. Whatever keeps momentum alive.

If the answer is “this will stick around”, I slow down earlier.  
I name things more carefully.  
I think about change before it happens.

Not because I’ve become disciplined —  
but because I’ve been burned enough times to recognise the pattern.

---

Every project is a data problem.

Some just haven’t admitted it yet.

Local storage is how we pretend it isn’t —  
long enough to see if the idea is worth the trouble.

And sometimes, that’s exactly the right move.
