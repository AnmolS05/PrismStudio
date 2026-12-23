# PrismStudio website

## Architecture

Run python -m http.server 8000 and open http://localhost:8000. The shared script handles navigation and FAQ interactions. The link check stays local and does not submit forms.

```mermaid
flowchart TD
    n0["Browser"] --> n1["HTML pages"] --> n2["Shared stylesheet"]
    n1["HTML pages"] --> n3["Navigation and FAQ script"]
```

### Local file checks

```sh
python -m unittest test_links.py
```
