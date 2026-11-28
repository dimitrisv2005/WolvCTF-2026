# This Is Wolv-01

**Category:** OSINT
**Flag:** `wctf{Pat_Herbert}`

## The challenge

A photo ([`challenge.jpg`](challenge.jpg)) of a distinctive stone tower, with a radio/communications theme. Track down what it is and answer the question the challenge asks.

## The solve

The building is a **Martello tower** that houses **Ye Olde Hurdy Gurdy Museum of Vintage Radio**, in **Howth, Ireland** — the Wikipedia article is the pivot:

<https://en.wikipedia.org/wiki/Ye_Olde_Hurdy_Gurdy_Museum_of_Vintage_Radio>

![Wikipedia — museum, curator Pat Herbert](solve.png)

The radio angle fits the "Wolv-01"/callsign framing: the tower has historic ties to early wireless (Marconi demonstrated from the hill in 1905), and a Morse-code amateur radio station, **EI0MAR**, operates from the museum.

The challenge asks for the museum's **former curator** — the man who built the collection over 60+ years and after whom the museum is (jokingly) named:

- **Curator:** Pat Herbert

```
wctf{Pat_Herbert}
```

## Takeaway

Landmark OSINT: identify the structure type (a **Martello tower** is a strong, searchable clue), pair it with the theme (vintage radio / amateur station `EI0MAR`), and the Wikipedia infobox hands you the specifics — location, established date, and the **curator's name**.

```
wctf{Pat_Herbert}
```
