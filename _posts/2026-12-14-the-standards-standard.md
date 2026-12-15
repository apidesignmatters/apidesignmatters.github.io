---
title: The Standards Standard
date: 2026-12-14 18:00:00 -0000
tag: the-language-of-api-design
layout: post
---

What language do we use to define standards?

{% include language-of-api-design-series.md %}

I hope I'm not repeating myself too much to state that I
enjoy the study of technical languages.
(See my very first post,
[The Language of API Design]({{'/2023/02/08/the-language-of-api-design'|relative_url}}),
or
[API Design First is not API Design First]({{'/2023/02/15/api-design-first-is-not-api-design-first'|relative_url}})
or
[Growing a Language]({{'/2023/04/18/growing-a-language'|relative_url}})
or
[Learning the Language of API Data]({{'/2023/05/18/learning-the-language-of-api-data'|relative_url}})
for starters. That is, I know I'm repeating myself, I just hope
I'm not doing it too often...)

![Banner graphic with large black block text on a blue background,
reading "The Standard Standard", black text on a yello background
reading "API Design Matters" and small teal text on a black background
(rotated 90 degrees clockwise) reading "David Biesack"]({{ '/assets/img/The-Standards-Standard.png' | relative_url}})

In _API Design Matters_, I've discussed many internet and API related
standards,
such as OpenAPI, JSON Schema, HTTP, and more.
Many of those standards are authored and maintained by
standards bodies such as IETF or OpenAPI Foundation or JSON Schema.
My new role as _Principal Technologist, Standards and Delivery_
at [Financial Data Exchange](https://financialdataexchange.org]
allows me to focus quite a bit on standards, and the
bodies that maintain those standards.

That of course makes me wonder about how teams go about
writing standards:

* What makes a good standard?
* What requirements exist for authoring standards?
* What is common or reusable about defining standards?

I've contributed to a number of API Style Guides over the years
(I've been principal author of API Style Guides at three
different companies in the last 13+ years.)
In doing so, I've read many style guides published
elsewhere, to learn from them.

A good place to start for finding existing style guides
is [The API Stylebook](https://apistylebook.com/design/guidelines/)
by Arnoud Lauret, the [API Handyman](https://apihandyman.io/)
(although this resource is a bit dated).

One quickly sees that many style guides reference IETF draft standards.
I.e. from the Stylebook, one of the earliest published style guides, the [adidas API design guidelines](https://apistylebook.com/design/guidelines/adidas-api-design-guidelines),
links to [RFC6648](https://www.rfc-editor.org/info/rfc6648/),
which establishes that the `X-` prefix for HTTP headers is _deprecated_.
RFC6648 in turn references \[[RFC2119](https://www.rfc-editor.org/info/rfc2119/)\]
which is defines specific terms to use in standard specifications.

RFC 2119 described itself as

> Key words for use in RFCs to Indicate Requirement Levels

What this means in practice is that RFC 2119 defines
specific terms to have specific meaning within a standards
document (such as in IETF draft standards), when
describing the specification - that is, what is
required when implementing a standard, what is optional,
and just as importantly, what is not allowed in the standard.

Common text you will find in IETF draft standards,
as well as standards defined by other standard setting
bodies, is as follows:

> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
> "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
> "OPTIONAL" in this document are to be interpreted as described in
> \[[RFC2119](https://www.rfc-editor.org/info/rfc2119/)\].

RFC 2119 then defines 5 specific term and their meaning
for us in standards documents:

1. MUST   This word, or the terms "REQUIRED" or "SHALL", mean that the
   definition is an absolute requirement of the specification.
2. MUST NOT   This phrase, or the phrase "SHALL NOT", mean that the
   definition is an absolute prohibition of the specification.
3. SHOULD   This word, or the adjective "RECOMMENDED", mean that there
   may exist valid reasons in particular circumstances to ignore a
   particular item, but the full implications must be understood and
   carefully weighed before choosing a different course.
4. SHOULD NOT   This phrase, or the phrase "NOT RECOMMENDED" mean that
   there may exist valid reasons in particular circumstances when the
   particular behavior is acceptable or even useful, but the full
   implications should be understood and the case carefully weighed
   before implementing any behavior described with this label.
5. MAY   This word, or the adjective "OPTIONAL", mean that an item is
   truly optional.  One vendor may choose to include the item because a
   particular marketplace requires it or because the vendor feels that
   it enhances the product while another vendor may omit the same item.
   An implementation which does not include a particular option MUST be
   prepared to interoperate with another implementation which does
   include the option, though perhaps with reduced functionality. In the
   same vein an implementation which does include a particular option
   MUST be prepared to interoperate with another implementation which
   does not include the option (except, of course, for the feature the
   option provides.)

<hr>

For example,
[JSON Schema Core 2020-12](https://json-schema.org/draft/2020-12/json-schema-core),
The
[Open API Specification 3.2.1](https://spec.openapis.org/oas/v3.2.1.html)
(and other releases) cites RFC 2119.
The Problem Details format,
[RFC 9457](https://www.rfc-editor.org/info/rfc9457/)
does as well.

Often, these terms are included in a section of the standard
titled "Requirements Language" or "Conventions and Terminology",
although the exact title varies. (It is probably going too
far for RFC 2119 to state that the section MUST or even SHOULD be titled
"Requirements Language".... we have much more important things
to think about than caring that much about naming/renaming things.)

RFC 2119 does state

> Authors who follow these guidelines
> should incorporate this phrase near the beginning of their document:

but even there, the RFC uses "should" not "SHOULD", so we should
not read too much into "should"...

Here is a short exceprt from the Problem Details (`application/problem+json`)
[RFC 9457](https://www.rfc-editor.org/info/rfc9457/) specification
using the MUST, MAY, and SHOULD key words:

> New problem type definitions MUST document:

> 1. a type URI (typically, with the "http" or "https" scheme)<br>
> 2. a title that appropriately describes it (think short)<br>
> 3. the HTTP status code for it to be used with<br>
>
> Problem type definitions MAY specify the use of the Retry-After response header (\[[HTTP](https://www.rfc-editor.org/info/rfc9457/#RFC9110)\], [Section 10.2.3](https://www.rfc-editor.org/info/rfc9110/#section-10.2.3)) in appropriate circumstances.
>
> A problem type URI SHOULD resolve to HTML
\[[HTML5](https://www.rfc-editor.org/info/rfc9457/#HTML5)\]
documentation that explains how to resolve the problem.

And just so I can finally reference an XKCD comic,
please note that ISO has it's own variant,
[](https://www.iso.org/sites/directives/current/part2/index.xhtml)
which define the use of
* [shall and shall not](https://www.iso.org/sites/directives/current/part2/index.xhtml#_idTextAnchor082),
* [should and should not](https://www.iso.org/sites/directives/current/part2/index.xhtml#_idTextAnchor085)
* [may](https://www.iso.org/sites/directives/current/part2/index.xhtml#_idTextAnchor088),
* [can and can not](https://www.iso.org/sites/directives/current/part2/index.xhtml#_idTextAnchor091)
* [must](https://www.iso.org/sites/directives/current/part2/index.xhtml#_idTextAnchor094)

Thus, I declare _Biesack's Standards Standard_:
> Any discussion of standards MUST reference
> [XKCD 927](https://xkcd.com/927/), with credit to Randall Munroe.
> Such references SHOULD be accompanied by the embedded XKCD
> image, published at `https://imgs.xkcd.com/comics/standards.png`:
>
> ![XKCD 927 commic](https://imgs.xkcd.com/comics/standards.png)

RFC2119 does not answer _all_ of my questions about authoring standards
(not even the most important ones), but it is a good start for helping
standards consistently use termninology to document requirements and
their semantics. Look for the RFC2119 language wherever fine
standards are published.

{% include discuss.md %}
