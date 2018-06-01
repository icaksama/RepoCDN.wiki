Add this code in tag `<head>`:

```jsonld
<script type="application/ld+json">
{
  "@context": "http://schema.org/",
  "@type": "BlogPosting",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "<data:blog.url/>"
  },
  "url": "<data:blog.url/>",
  "headline": "<data:blog.pageName/>",
  "datePublished": "<data:post:timestamp/>",
  "dateModified": "<data:post:timestamp/>",
  "publisher": {
    "@type": "Organization",
    "@id": "<data:blog.homepageUrl/>#organization>",
    "name": "<data:blog.title/>",
    "logo": {
      "@type": "ImageObject",
      "url": "https://raw.githubusercontent.com/icaksama/RepoCDN/master/WebLogo/<data:blog.title/>-Organization.jpg",
      "width": 600,
      "height": 60
    }
  },
  "image": {
    "@type": "ImageObject",
    "url": "<data:post.thumbnailUrl/>",
    "width": <data:post.thumbnailUrl.width/>,
    "height": <data:post.thumbnailUrl.height/>
  },
  "articleSection": "<data:blog.labels/>",
  "description": "<data:blog.metaDescription/>",
  "author": {
    "@type": "Person",
    "name": "<data:post.author/>",
    "url": "<post.authorProfileUrl/>"
  },
  "commentCount": "<data:post.numComments/>",
  "comment": [
    <b:loop values="data:post.comments" var="comment">
    {
      "@type": "Comment",
      "dateCreated": "<data:comment.timestamp/>",
      "description": "<data:comment.body/>",
      "author": {
        "@type": "Person",
        "name": "<data:comment.author/>",
        "url": "<data:comment.authorUrl/>"
      }
    },
    </b:loop>
  ]
}
</script>
```