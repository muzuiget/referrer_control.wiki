# Referrer Control

At first, you must know what is [Referer][].

[Referer]: http://en.wikipedia.org/wiki/HTTP_referer

## Term

Suppose there are a html page `http://www.example.com/index.html`, it include a image, it's source look like:

    <!DOCTYPE html>
    <html>
    <head>
        <title>Just test</title>
    </head>
    <body>
        <img src="http://www.mozilla.org/firefox-logo.png"/>
    </body>
    </html>

When you visit this page, Firefox will send http request like:

    GET /firefox-logo.png HTTP/1.1
    Host: www.mozilla.org
    Referer: http://www.example.com/index.html

In extension term, `http://www.example.com/index.html` call _source_. and `http://www.mozilla.org/firefox-logo.png` call _target_.

## Same Domains

Same domains mean _source_ and _target_ their domains  whether the same, but note the root domain and sub-domain situations.

**example 1:**

* source: `http://www.example.com/index.html`
* target: `http://www.example.com/test.html`

Yes, because both are `www.example.com`.

**example 2:**

* source: `http://www.example.com/index.html`
* target: `http://www.mozilla.org/firefox-logo.png`

No, because one is `www.example.com`, another is `www.mozilla.org`.

**example 3:**

* source: `http://cdn.example.com/index.html`
* target: `http://static.example.com/image.png`

Depend on option "Treat subdomains as different domains", aka _stict mode_. If the option is checked, the result is no, otherwise yes.

## Policy

Suppose in this case

* source: `http://www.example.com/index.html`
* target: `http://www.mozilla.org/firefox-logo.png`

Each policy mean

* skip: No change, keep it as `http://www.mozilla.org/firefox-logo.png`.
* empty: Make it an empty string, that is remove it.
* sourcehost: Change to `http://www.example.com/`, because host is `www.example.com`.
* sourcedomain: Change to `http://example.com/`, because the domain is `example.com`.
* targethost: Change to `http://www.mozilla.org/`, like _sourcehost_.
* targetdomain: Change to `http://mozilla.org/`, like _sourcedomain_.

Note that if the url is IP address like `http://127.0.0.1/index.html`, sourcedomain/targetdomain just like sourcehost/targethost.

## Priority

Some sites functions may rely on the `Referer` string, so if you find any page broken, you can

* Just deactivate the button let the extension stop working.
* Switch the default policy, find if it work on another policy.
* Write a custom policies for that site.

Custom policies have higher priority than default policy. That is if don't find any match custom policy, then use default policy.

## Custom Policies

Currently just provide a textarea to custom. Later version may provide a better GUI.

The text is a json text, here is example:

    [
    {
        "source": "*.google.com/search*",
        "value": "empty"
    },
    {
        "target": "*.disqus.com/*",
        "value": "skip"
    }
    ]

The json is a Array with policy object, the policy object has keys `source`, `target`, `value`.

* `source` and `target` is wildcard, if starts with and ends with `/`, then is regular expression, for example, `"*.disqus.com/*"` is equls to `"/^.*.disqus.com\/.*$/"`. If the key is ignore, mean any url, but at least have one.

* `value` can be policy string which mention in Policy section above. Also can be custom url, must starts with `http://` or `https://`.

If you want to see format error, you can run Firefox in terminal, see the output.


