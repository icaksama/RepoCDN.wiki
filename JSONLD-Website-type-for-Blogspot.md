Add once in `<head>` section on Homepage:
```jsonld
<script type='application/ld+json'>
          {
            "@context": "https://schema.org",
            "@type": "WebSite",
            "@id": "#website",
	    "url": "<data:blog.homepageUrl/>",
            "name": "<data:blog.title/>",
            "potentialAction": {
              "@type": "SearchAction",
              "target": "<data:blog.homepageUrl/>search?q={search_term_string}",
              "query-input": "required name=search_term_string"
            }
          }
</script>
```
