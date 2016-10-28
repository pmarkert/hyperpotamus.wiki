# Hyperpotamus Documentation
## Overview
Hyperpotamus allows users to write simple, human-readable scripts using YAML or JSON to automate the processing of HTTP requests and then validating or capturing data from the responses. Hyperpotamus allows for dynamic variables to be used to parameterize request parameters. These dynamic values can be passed in by the user on the command-line, read from a .csv data-file, and/or captured from the responses of previous requests. Hyperpotamus includes excellent support for handling JSON/HTML/XML responses, however it can work with any text-based format. A plugin engine and the embedded javascript engine allows developers to easily extend the processing capabilities beyond what is included out-of-the-box.

The script syntax for hyperpotamus aims to be very short and readable using YAML/JSON. As a result, hyperpotamus allows for a lot of shortcuts and simplifications. At the same time, it is possible to write very powerful scripts.

```YAML
# Example of a simple script
http://www.somesite.com/simple_script
```

```YAML
# Example of POSTing a username/password to a login form
- request:
    url: http://www.somesite.com/login
    method: POST
    form:
      username: <% username %>
      password: <% password %>
```

```YAML
# Example of hitting a JSON API and using data from one response to make other API calls
- request:
    url: http://www.somesite.com/api/customers/<% customer_id | urlencode %>
    json: true
  response:
    - json:
        customer_name: "$.customer.name"
        order_ids: [ "$.orders.*.id" ]
    - print: The customer's name is <% customer_name %>

# Captured an array of order_ids, so let's print out the status/delivery-date for each one    
- request:
    url: http://www.somesite.com/api/orders/<% order_ids | current | urlencode %>
  response:
    - json:
        order_status: "$.status"
        delivery_date: "$.delivery_date"
    - print: Order #<% order_id | current %>, status=<% order_status %>, delivery_date=<% delivery_date %>
    - iterate: order_ids
```

Have you ever used [curl](https://curl.haxx.se/) to automate sending an HTTP request? Have you ever tried to create multi-step scripts that use data from the response of one request as input to another request? I can be done, but typically leads to very ugly and hard to maintain shell scripts. Hyperpotamus fits nicely as a replacement. 

Have you ever needed to describe the parameters or options for an HTTP request (perhaps you were documenting an API)? Many times people will include sample requests or curl command-lines. Hyperpotamus is written in a nice human-readable format, excellent for documenting requests parameters.

## Documentation Index
Here are links to the relevant sections of the documentation
* [Scripts](wiki/scripts)
* [Response actions](wiki/response-actions)
* [Interpolation](wiki/interpolation)
* [Sessions](wiki/sessions)
* [Command-line Interface](wiki/command line interface)
* [Normalization](wiki/normalization)
* [Event Callbacks](wiki/callbacks)
* Additional Examples
  * [USPS Zip Code Lookup](wiki/example-usps)

## Quickstart
Let's create an example that will scrape the "word of the day" from the Merriam Webster dictionary site.

Start by creating your [hyperpotamus script](wiki/scripts) and save it as `word_of_the_day.yml` 

    request: http://www.merriam-webster.com/word-of-the-day/
    response:
      jquery: .main_entry_word
      capture:
        todays_word: text
**NOTE**: Indentation is important

This script says that we want to go to the url <http://www.merriam-webster.com/word-of-the-day/> and use [a jquery action](wiki/response-actions#jquery) to look for an html element that has a class of "main_entry_word". Once we find that element on the page, we capture the text of the element into a [session](wiki/sessions) variable named "todays_word".

Now run the script using the [command-line tool](wiki/command line interface)

    hyperpotamus word_of_the_day.yml -e "<% todays_word %>"

You should see today's word printed to the console.

For a more in-depth example, please see [USPS scripting example](wiki/example-usps)