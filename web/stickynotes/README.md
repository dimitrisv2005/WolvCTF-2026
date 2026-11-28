# StickyNotes

**Category:** Web
**Flag:** `wctf{idor_is_not_a_real_lock}`

## The challenge

> I keep all my notes in StickyNotes. Surely nobody else can read them.

A tiny Flask app ([`app.py`](app.py)) where you pick a username and keep private notes. The source archive ships a placeholder `wctf{sample_flag}`; the real flag lives on the server.

## Reading the source

The whole app is ~70 lines. Two things jump out:

```python
notes = {
    1: {"owner": "admin", "title": "Flag", "body": FLAG},
    2: {"owner": "admin", "title": "Meeting", "body": "Standup at 10."},
}
```

Note **id 1** belongs to `admin` and its body *is the flag*.

The login route blocks you from *becoming* admin:

```python
if name.lower() == "admin":
    return "Nice try.", 403
```

So the intended "lock" is: you can't log in as admin, and the notes list only shows notes you own:

```python
mine = {i: n for i, n in notes.items() if n["owner"] == user}
```

## The bug

But the per-note view route never checks ownership — only that *someone* is logged in:

```python
@app.route("/note/<int:note_id>")
def view_note(note_id):
    if "user" not in session:
        return redirect("/")
    note = notes.get(note_id)      # <-- any id, no owner check
    if not note:
        abort(404)
    return render_template_string(VIEW, note=note)
```

That's a textbook **IDOR** (Insecure Direct Object Reference). The listing filters by owner, but the direct object lookup doesn't. The ownership check was only ever enforced in the UI that builds the list.

## The solve

1. Log in as any non-admin username (e.g. `test`).
2. Request `admin`'s note directly by its ID:

```
GET /note/1
```

![Note 1 showing the flag](solve.png)

```
wctf{idor_is_not_a_real_lock}
```

## Takeaway

Hiding an object from the list view isn't access control. Every object-fetching endpoint needs its own authorization check — here, `note["owner"] == session["user"]` — not just the code path that happens to render the menu.

```
wctf{idor_is_not_a_real_lock}
```
