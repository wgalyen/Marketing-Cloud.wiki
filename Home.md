# How to create links and redirects in Marketing Cloud

## Links and URLs

Let's say we want to create a simple link to marketing cloud webpage.

We then have **2 choices**: make an **absolute** or a **relative** URL.

It's ill advised to use an absolute URL, since the domain name or the page link might change with time.

Therefore, using the method *[CloudPagesURL](https://developer.salesforce.com/docs/atlas.en-us.noversion.mc-programmatic-content.meta/mc-programmatic-content/cloudpagesurl.htm)* seems the most appropriate and only requires the id of your page, which can be found in each page's parameters.

```html
<a href="%%=CloudPagesURL(1234)=%%"></a>
```

But in the case of links in HTML emails, this method is not enough. As a matter of fact, using CloudPagesURL in the `href` attribute of an `<a>` tag will most likely result in a ~~broken link~~ because of the added parameters (such as tracking parameters and so on).

```html
<a href="%%=CloudPagesURL(1234)=%%?color=blue"></a>
```

`https://example.com?color=blue?utm_medium=email`

To avoid broken links, please use the  [RedirectTo](https://developer.salesforce.com/docs/atlas.en-us.noversion.mc-programmatic-content.meta/mc-programmatic-content/redirectto.htm) and **Concat** methods. This will create a proper URL string with every additional parameter and the correct separator.

```html
<a href="%%=RedirectTo(CONCAT(CloudPagesURL(1234),'?color=blue'))=%%"></a>
```

`https://example.com?color=blue&utm_medium=email`

## Passing parameters

Passing parameters with CloudPagesURL is very easy. Just follow the page's id with one or multiple key value pairs separated by a comma.

```html
<a href="%%=RedirectTo(CONCAT(CloudPagesURL(1234,'color','blue')))=%%"></a>
```

The best part is that every parameter will be automatically encoded and you don't have to do it yourself with [Base64Encode](https://developer.salesforce.com/docs/atlas.en-us.noversion.mc-programmatic-content.meta/mc-programmatic-content/Base64Encode.htm) or any other method.

`https://example.com?qs=04aec956c750c89a293f17f771dfe284`

The parameters can then be fetched with a simple [RequestParameter](https://developer.salesforce.com/docs/atlas.en-us.noversion.mc-programmatic-content.meta/mc-programmatic-content/requestparameter.htm) method without even decoding them.

```html
%%[
    SET @Color = RequestParameter('color')
]%%
```

## Redirects

Not unlike the RedirectTo method, **Redirect** required **Concat** to function properly.

Use the CloudPageURL method within just as you did before.

```html
%%[
    Redirect(CONCAT(CloudPagesURL(1234,'color','blue')))
]%%
```

