Hi  pawamoy

Thanks a lot for creating mkdocstrings and pytkdocs! It's great to see the rise of auto-documentation with mkdocs, too.

I've been mainly using sphinx in the past but I start see a great benefit in using mkdocs and your packages because of simplicity and ease of development. Sphinx' code base is huge and has a lots of complexity. 

I've recently created the [autodoc_pydantic]() sphinx extension to allow proper automated documentation for pydantic models/settings. I'm thinking about adding support for mkdocstrings, too. In fact, I would really like to.

However, I've come across some issues while experimenting with pytkdocs in regard to pydantic models:

- default values for class attributes are not fetched
- root validators are not picked up
- standard doc strings for fields are not collected (currently the field description is used instead)

I can see two possible approaches to tackle these points:

1. Adjust pytkdocs' code base to support custom pydantic requirements.
2. Allow extensions to handle introspection for custom classes much like sphinx.ext.autodoc offers.

The former approach works on short term (as it already partially does for pydantic). However, I guess it's not the best solution on long term because all logic about custom types is entangled in pytkdocs' core. There are more use cases other than pydantic which would require the same treatment and ultimately they would all need to go in pytkdocs's core.

The latter approach seems much more flexible because it would allow external developers to extend pytkdocs' core to support custom types. Hence, pytkdocs remains lean and supports the python defaults only while offering an interface to register custom *collectors*. This is currently possible with sphinx.ext.autodoc which is really great. I would love to see the same with pytkdocs.

I scanned through some of the existing issues which also touch this topic. I'm interested to know where you're currently heading and what the roadmap looks like.



