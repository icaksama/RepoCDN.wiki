Add once in `<head>` section hompage:
```jsonld
<script type='application/ld+json'>
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "url": "<data:blog.homepageUrl/>",
  "sameAs": [
    "https://www.facebook.com/ATOOMLite.Center/",
    "https://www.instagram.com/atoomlite/",
    "https://id.linkedin.com/in/atoomlite/",
    "https://plus.google.com/u/1/110948852748396392420?hl=id",
    "https://www.youtube.com/icaksamadotcom",
    "https://twitter.com/ATOOMLite/"
  ],
  "@id": "<data:blog.homepageUrl/>#organization",
  "name": "<data:blog.title/>",
  "logo": "https://raw.githubusercontent.com/icaksama/RepoCDN/master/WebLogo/xFoodish.png"
}
</script>
```