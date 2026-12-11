# Ramya Shenoy Artist Website

Personal portfolio site for contemporary figurative painter [Ramya Shenoy](https://www.ramyashenoy.art).

## Pages

- `index.html`: Home / work overview
- `acts-of-defiance.html`: Series gallery
- `chrysalis.html`: Series gallery
- `about.html`: Biography and artist statement
- `cv.html`: Exhibitions and education
- `contact.html`: Studio inquiry form

## Local preview

Open `index.html` in a browser, or from this folder:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Contact form

The contact page sends through [Web3Forms](https://web3forms.com/) (browser AJAX). On submit it validates a real reply-to email (plus name/message substance, honeypot, and a math check), shows a “Sending…” state, then redirects to `thank-you.html`.

Set the public access key in `contact-config.js` (`window.RAMYA_CONTACT.web3formsAccessKey`). Create a free key at https://web3forms.com using the studio email.
