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

The contact page uses a classic [FormSubmit](https://formsubmit.co/) HTML POST (not AJAX, which Cloudflare CORS blocks) to deliver messages to the studio email. The first submission may require a one-time email confirmation from FormSubmit.
