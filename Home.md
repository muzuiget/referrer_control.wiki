# Referrer Control

At first, you must know what is [Referer][].

[Referer]: http://en.wikipedia.org/wiki/HTTP_referer

## Term

Suppose there are a html page `http://www.example.com/index.html`, it include a image and a link, it's source look like:

    <!DOCTYPE html>
    <html>
    <head>
        <title>Just test</title>
    </head>
    <body>
        <img src="http://www.mozilla.org/firefox-logo.png"/>
        <a href="http://www.mozilla.org/">Link</a>
    </body>
    </html>

When you visit this page, Firefox will send a http request to get the image, the data what browser like:

    GET /firefox-logo.png HTTP/1.1
    Host: www.mozilla.org
    Referer: http://www.example.com/index.html

When you click the link, it's similar:

    GET / HTTP/1.1
    Host: www.mozilla.org
    Referer: http://www.example.com/index.html

The `Referer` line tell the server which page referrer the image and where you come from.

In extension term, `http://www.example.com/index.html` call _source_. and `http://www.mozilla.org/firefox-logo.png` call _target_.

## Blank Source Request

According to the web standard, in some situations, Firefox won't add Referer header the http request. 

For example:

* Type or paste the url in location bar, hit Enter to open it.
* Open url from bookmark/history.
* Open url by OS or desktop application.
* Source url is "https://" protocol , but the target url is "http://" protocol.

The request create by these situations call "blank source request" in extension term.

Because there are no Referer header be send to server, there are no privacy problem. If add one, maybe it will break the page. So by default, the extension skip handle these type requests, let them go directly immediately.

But some people need the extension add Referer header in this type request. For example, a web developer is hacking a referrer-protected web api url, he constructing the url in his program, debug the url arguments in localtion bar to review the response.

So, there is an option "handle blank source request" in preference. When it is checked, extension will add the Referer header for this type request according to default policy and site-spec rules.


In extension term, call these requests as "blank source request".

## Same Domains

There are a option "ignore same domains request", that is "only handle third-party request" or "only handle cross-site request".

Same domains mean _source_ and _target_ their domains  whether the same, but note the base domain and sub-domain situations.

**example 1:**

* source: `http://www.example.com/index.html`
* target: `http://www.example.com/test.html`

Yes, because the domain both are `www.example.com`.

**example 2:**

* source: `http://www.example.com/index.html`
* target: `http://www.mozilla.org/firefox-logo.png`

No, because base domain is not the same, one is `www.example.com`, another is `www.mozilla.org`.

**example 3:**

* source: `http://www.example.com/index.html`
* target: `http://www.example.com.hk/index.html`

No, because base domain is not the same, one is `example.com`, another is `example.com.hk`.

**example 4:**

* source: `http://cdn.example.com/index.html`
* target: `http://static.example.com/image.png`

Base domain is the same, but the subdomain part is not. So depend on option "Treat subdomains as different domains", aka _stict mode_. If the option is checked, the result is no, otherwise yes.

## Policy

Suppose in this case

* source: `http://www.example.com/index.html`
* target: `http://www.mozilla.org/firefox-logo.png`

Each policy mean

* skip: No change, keep it as `http://www.example.com/index.html`.
* remove: Don't send the header.
* source host: Change to `http://www.example.com/`, because host is `www.example.com`.
* source domain: Change to `http://example.com/`, because the base domain is `example.com`.
* target host: Change to `http://www.mozilla.org/`, like _source host_.
* target domain: Change to `http://mozilla.org/`, like _source domain_.
* target url: Change to `http://www.mozilla.org/firefox-logo.png`.

Note that if the url is IP address like `http://127.0.0.1/index.html`, _source domain_ and _target domain_ just like _source host_ and _target host_.

## Priority

Some sites functions may rely on the `Referer` string, so if you find any page broken, you can

* Just deactivate the button let the extension stop working.
* Switch the default policy, find if it work on another policy.
* Write a custom rule for that site.

Custom rules have higher priority than default policy. That is if don't find any match custom rule, then use default policy.

## Rules

There GUI tools for manager custom rules. Each rule have follow fields:

* source
* target
* value
* comment

_source_ and _target_ is wildcard or regular expression, both should **match the whole url**. 

If starts with and ends with `/`, then is treat as regular expression, otherwise is wildcard.

Wildcard finally will be compile to regular expression, so there are no performance difference.

For example, `http://*.google.com/*` is equals to `/^http:\/\/.*.google.com\/.*$/`.

Notice, if you use wildcard `http://*.google.com/*`, it just match the subdomains url, not include the base domain *google.com*, so if you want to match the base domain, you must add another rule, then set the value to `http://google.com/*`.

Or you can use regular expression `/https?://(google\.com|.+.google\.com)/.*/`, this also can match http and https protocol.


