# Hyperpotamus Documentation
## Overview
Hyperpotamus allows users to write simple, human-readable scripts using YAML or JSON to automate the processing of HTTP requests and then validate or capture data from responses. Hyperpotamus allows for dynamic variables to be used to parameterize request parameters. These dynamic values can be passed in on the command-line, read from a .csv data-file, and/or captured from the responses of previous requests. Hyperpotamus includes excellent support for parsing JSON/HTML/XML responses, however it can work with any text-based format. The extensible plugin framework and the embedded javascript engine allow developers to easily extend the processing capabilities beyond what is included out-of-the-box.

The script syntax for hyperpotamus is written in YAML/JSON and aims to be very short and readable. Even though hyperpotamus handles very simple scripts, it also supports very powerful multi-step processes.

The simplest script possible is just a single URL. Hyperpotamus will make a request to the specified URL
and will throw an error if the response does not return with a 200 status code (after following any redirects).
```YAML
http://www.somesite.com/simple_script
```

This is an example of submitting a POST request with a user-supplied username/password to a login form
```YAML
- request:
    url: http://www.somesite.com/login
    method: POST
    form:
      username: <% username %>
      password: <% password %>
```

How about a multi-step script talking to a JSON api? This one retrieves a list of orders for a customer from an imaginary API and then loops through each order, printing out some details.
```YAML
- request:
    url: http://www.somesite.com/api/customers/<% customer_id | urlencode%>
    json: true
  response:
    - json:
        customer_name: "$.customer.name"
        order_ids: [ "$.orders.*.id" ]
    - print: The customer's name is <% customer_name %>

# We captured an array of order_ids, so let's print out the status/delivery-date for each one    
- request:
    url: http://www.somesite.com/api/orders/<% order_ids | current | urlencode %>
  response:
    - json:
        order_status: "$.status"
        delivery_date: "$.delivery_date"
    - print: Order #<% order_id | current %>, status=<% order_status %>, delivery_date=<% delivery_date %>
    - iterate: order_ids
```

Have you ever used [curl](https://curl.haxx.se/) to automate sending an HTTP request? Not too hard. Have you ever tried creating multi-step scripts that dynamically replace parameter values? Or parsing data from the response of one request to use as input to another request? Sure it can be done, but it typically leads to very ugly and hard to maintain shell scripts. Hyperpotamus aims to make for a much easier and elegant replacement. 

Have you ever needed to describe the parameters or options for an HTTP request (perhaps you were documenting an API)? Many times people will include sample requests or curl command-lines. Since hyperpotamus uses an easily-readable format for describing requests with parameters, it can be excellent for documentation.

Here is a quick-list of some features:
* JSON/YAML format for scripts is easy to read and edit.
* <% macro %> syntax for replacing variables in the current session.
* if/then/else and boolean logical (and/or/not) operations
* data driven input for bulk operations (run a script for each row of a .csv file)
* array processing, looping and iteration
* easy response processing for JSON using JsonPath
* easy response processing for HTML using JQuery
* easy response processing for XML using XPath
* regex/text matching (or capture) from responses
* powerful macro transformation pipeline to format data <% value | urlencode %> or <% value | upcase %>
* support for date/time parsing, formatting, and manipulation
* powerful request control (user-agent impersonation, custom headers, cookie handling, proxy handling and authentication)
* randomization for values
* custom javascript functions for advanced control
* base64 encoding/decoding, sha1, md5 hashing
* save response data to files
* tons more...

## Documentation Index
Here are links to the relevant sections of the documentation
* [Basics](wiki/basics) - Installation, Updating, Uninstalling.
* [Scripts](wiki/scripts) - Script structure
* [Sessions](wiki/sessions) - Session/Context Data
* [Actions](wiki/actions)
    * [Action Reference](wiki/action-reference)
* [Interpolation](wiki/interpolation) - Macro replacement
    * [Pipes Reference](wiki/pipes) - Macro pipe/filter reference
* [Normalization](wiki/normalization)
* [Command-line Interface](wiki/command-line-interface)
* [Writing Action Plugins](wiki/writing-action-plugins)
* [Debugging](wiki/debugging) - Debugging hyperpotamus scripts and plugins
* [Event Callbacks](wiki/callbacks)

## Quickstart
Let's create an example that will scrape the "word of the day" from the Merriam Webster dictionary site.

Start by creating your [hyperpotamus script](wiki/scripts) and save it as `word_of_the_day.yml` 

```YAML
request: http://www.merriam-webster.com/word-of-the-day/
response:
  - jquery: div.word-header h1
    capture:
      todays_word: text
  - print: <% todays_word %>
```
**NOTE**: With YAML, indentation is important

This script says that we want to go to the url <http://www.merriam-webster.com/word-of-the-day/> and use [a jquery action](wiki/action-reference#jquery) to look for an html element that has a class of "main_entry_word". Once we find that element on the page, we capture the text of the element into a [session](wiki/sessions) variable named "todays_word".

Now run the script using the [command-line tool](wiki/command line interface)

    hyperpotamus word_of_the_day.yml

You should see today's word printed to the console.