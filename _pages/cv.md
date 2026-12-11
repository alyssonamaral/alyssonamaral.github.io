---
layout: null
permalink: /cv/
title: CV
nav: true
nav_order: 5
sitemap: false
# The navbar "CV" tab lands here and is sent straight to the PDF.
# To update the CV, replace assets/pdf/cv.pdf.
---

<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>CV · {{ site.first_name }} {{ site.last_name }}</title>
    <meta http-equiv="refresh" content="0; url={{ '/assets/pdf/cv.pdf' | relative_url }}" />
    <link rel="canonical" href="{{ '/assets/pdf/cv.pdf' | absolute_url }}" />
    <script>
      window.location.replace("{{ '/assets/pdf/cv.pdf' | relative_url }}");
    </script>
  </head>
  <body>
    <p>Redirecting to the <a href="{{ '/assets/pdf/cv.pdf' | relative_url }}">CV (PDF)</a>…</p>
  </body>
</html>
