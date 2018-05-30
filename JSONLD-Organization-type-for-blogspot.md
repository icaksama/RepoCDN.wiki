Add once in `<head>` section hompage:
```jsonld
<script type='application/ld+json'>
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "<data:blog.homepageUrl/>#organization",
  "name": "<data:blog.title/>",
  "url": "<data:blog.homepageUrl/>",
  "sameAs": [
    "https://www.facebook.com/ATOOMLite.Center/",
    "https://www.instagram.com/atoomlite/",
    "https://id.linkedin.com/in/atoomlite/",
    "https://plus.google.com/u/1/110948852748396392420?hl=id",
    "https://www.youtube.com/icaksamadotcom",
    "https://twitter.com/ATOOMLite/"
  ],
  "logo": {
    "@type": "ImageObject",
    "url": "https://raw.githubusercontent.com/icaksama/RepoCDN/master/WebLogo/<data:blog.title/>-Organization.jpg",
    "width": 600,
    "height": 60
  }
}
</script>
```