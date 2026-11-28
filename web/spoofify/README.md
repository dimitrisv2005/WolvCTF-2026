# Spoofify

**Category:** Web
**Flag:** `wctf{pr3m1um_pl4yl1st_n0_p4ym3nt_n33ded}`

## The challenge

> Spoofify has Free and Premium tiers. Premium listeners get no ads, offline downloads, and an unlock code for this week's unreleased drop.
>
> You're on Free... or are you?
>
> Hint: The site has to remember your plan somehow. Check what your browser is sending back on every request.

![Challenge description](challenge.png)

The landing page loads as a **Free** account. Premium listeners are promised an exclusive unlock code — which smells like where the flag lives.

![Free plan](free-page.png)

## First look

The hint is doing a lot of the work here: *"the site has to remember your plan somehow"* and *"check what your browser is sending back on every request."* That's a cookie.

I opened the request in the proxy and found a single, gloriously un-signed cookie:

```
Cookie: sid=free
```

No JWT, no HMAC, no session lookup — just the plan name sitting in plaintext in the `sid` cookie. The server trusts it verbatim.

## The solve

Flip the cookie from `free` to `premium` and resend the request for `/`:

```
Cookie: sid=premium
```

The server re-renders the card as a Premium account and drops the "unreleased drop" unlock code straight into the page:

![Premium response with flag](solve.png)

```html
<p>Welcome, Premium listener. No ads, offline downloads, and your
   exclusive unlock code for this week's unreleased drop:</p>
<div class="flagbox">
  <code>wctf{pr3m1um_pl4yl1st_n0_p4ym3nt_n33ded}</code>
</div>
```

## Takeaway

Classic client-side trust. The authorization state (the plan tier) lived entirely in a cookie the client fully controls, with nothing binding it to the server. A signed/opaque session ID resolved server-side would have killed this instantly.

```
wctf{pr3m1um_pl4yl1st_n0_p4ym3nt_n33ded}
```
