
This article explains how to create a link in an email message with an expiration date using AMPScript in Salesforce Marketing Cloud.

# How it works

In order to create a link with an expiration date, we need to build an email with an encoded link and a page that will redirect the customer to another page upon success or fail.

# Email message

There is no need to use Base64Encode or any other 

```html
%%[
    SET @RedirectPageID = 1234
    SET @SendDate = SystemDateToLocalDate(NOW())
    SET @ExpiredIn = 1
    SET @Destination = 'http://example.com'
    SET @Fallback = 'http://google.com'
]%%
<a href="%%=RedirectTo(CloudPagesURL(@RedirectPageID,'SendDate',@SendDate,'ExpiredIn',@ExpiredIn,'Destination',@Destination,'Fallback',@Fallback)=%%">
    Click me
</a>
```

# Redirect page

The only goal of this page is to check if the link has expired and redirect the customer to another page, where the data will be processed accordingly.

Once we capture the send data and the number of days after which the link expires, it's very easy to create a comparison using the [DateDiff](https://developer.salesforce.com/docs/atlas.en-us.noversion.mc-programmatic-content.meta/mc-programmatic-content/DateDiff.htm) function.

```html
%%[
    SET @SendDate = QueryParameter("SendDate")
    SET @ExpiredIn = QueryParameter("ExpiredIn")
    SET @Destination = QueryParameter("Destination")
    SET @Fallback = QueryParameter("Fallback")
    SET @Today = SystemDateToLocalDate(NOW())

    IF DateDiff(@SendDate,@Today,'D') >= @ExpirationInDays THEN
    	Redirect(@Destination)
    ELSE
    	Redirect(@Fallback)
    ENDIF    
]%%
```

Note that the [DateDiff](https://developer.salesforce.com/docs/atlas.en-us.noversion.mc-programmatic-content.meta/mc-programmatic-content/DateDiff.htm) function will result in a 500 error if one of the compared values is null or empty. It's always better to add an extra condition in order to avoid breaking our code.

```html
%%[
    SET @SendDate = QueryParameter("SendDate")
    SET @ExpiredIn = QueryParameter("ExpiredIn")
    SET @Destination = QueryParameter("Destination")
    SET @Fallback = QueryParameter("Fallback")
    SET @Today = SystemDateToLocalDate(NOW())

    IF NOT EMPTY(@SendDate) AND NOT EMPTY(@ExpiredIn) THEN
    	IF (DateDiff(@SendDate,@Today,'D') >= @ExpiredIn) THEN
    		Redirect(@Destination)
    	ELSE
    		Redirect(@Fallback)
    	ENDIF 
    ELSE
    	Redirect(HTTPRequestHeader("Referer"))
    ENDIF 
]%%
```

This example supports the date **difference in days**, but you are obviously free to use whatever time measure you like.

