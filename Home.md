# Overview
Hyperpotamus allows users to write simple, human-readable scripts using YAML or JSON to automate the processing of computer tasks. Hyperpotamus is commonly used to parse and print out data, execute other programs or send HTTP requests. Hyperpotamus allows dynamic variables to be used to parameterize actions and can validate or capture data from action responses to use in subsequent actions. 

The values for these dynamic variables can be:
1. Set or overridden directly in the script
2. Read from the user in response to an input prompt
3. Passed in as parameters on the command-line
4. Read as columns from a .csv data-file
5. Loaded from one or more YAML/JSON files

Hyperpotamus includes support for parsing JSON/HTML/XML HTTP responses, however it can work with any text-based format. The extensible plugin framework and the embedded javascript engine allow developers to easily extend the processing capabilities beyond what is included out-of-the-box.

The script syntax for hyperpotamus is written in YAML (or JSON). Even though hyperpotamus scripts aim to be very short and readable, powerful multi-step processes are also supported.

As an example, let's say that we want to make a request to a web-page. To do this, we can use the `request` action. Hyperpotamus will make a request to the specified URL and by default will raise an error if the response does not return with a 200 status code (after following any redirects). 

```YAML
request: https://github.com/pmarkert/hyperpotamus
```

There are many options that can be set to customize the request and response handling. Here is an example of making a POST request to a hypothetical login form using the supplied username/password.
```YAML
- prompt:
    username: Username
    password:
      message: Password
      hidden: true
- request:
    url: http://httpbin.org/post
    method: POST
    form:
      username: <% username %>
      password: <% password %>
```

Ever used [curl](https://curl.haxx.se/) to automate sending an HTTP request? Have you ever tried creating multi-step scripts that dynamically replace parameter values? Or parsing data from the response of one request to use as the input to another request? It can be done, but it typically results in ugly, hard to maintain shell scripts. Hyperpotamus aims to provide a simpler and more elegant solution.

Compare the above script with the curl equivalent:
```bash
curl 'http://httpbin.org/post' \
-X POST \
-H 'Content-Type: application/x-www-form-urlencoded' \
-d 'username=$USERNAME&password=$PASSWORD'
```

Have you ever needed to describe the parameters or options supported by an HTTP endpoint? Perhaps you were documenting an API or giving an example of a request that produced a problem. Many times people will include sample requests using curl command-lines. Since hyperpotamus uses an easily-readable format for describing requests with parameters, hyperpotamus scripts can be excellent examples for documentation.

Here is a quick-list of some hyperpotamus features:
* JSON/YAML format for scripts is easy to read and edit.
* `<% macro %>` syntax for replacing values.
* if/then/else and boolean logical (and/or/not) operations
* data driven input for bulk operations (run a script for each row of a .csv file)
* array processing, looping and iteration
* easy response processing for JSON using JsonPath
* easy response processing for HTML using JQuery
* easy response processing for XML using XPath
* regex/text matching (or capture) from responses
* powerful macro transformation pipeline to format data `<% value | substring,3 | upcase | urlencode %>`
* support for date/time parsing, formatting, and manipulation
* powerful HTTP request control (user-agent impersonation, custom headers, cookie handling, proxy handling and authentication)
* randomization for numerical values or array elements
* custom javascript functions and plugins for advanced control
* base64 encoding/decoding, sha1, md5 hashing
* save binary/text response data to files
* loading in additional mapping files and lookup data
* supports file/directory inclusion to modularize common scripts portions
* tons more...

### Spotify Music Image example
Let's take a peek at a more complex, but fun example. This prompts the user for the name (or part of a name) of a musical artist and then queries the Spotify JSON API for matches. For each matching artist on the first page of results, the script downloads and saves the first linked image into a sub-folder called "images", naming the image after the name of the artist. The most complex part of this script is the JSONPath expressions which include a filter to remove any items that do not have any images.


```YAML
- prompt:
    artist: Please enter all or part of an artist's name

- request:
    url: https://api.spotify.com/v1/search?q=<% artist | urlencode %>&type=artist
  response:
    - status: 200
    - json: # Capture arrays of the names and first image url. Some artists don't have any images, so filter.
        names: [ "$.artists.items[?(@.images[0])].name" ]
        images: [ "$.artists.items[?(@.images[0])].images[0].url" ]

- request:
    url: <% images | current %>
    encoding: null # Important for downloading binary data
  response:
   - save: 'images/<% names | current %>.jpeg'
   - iterate: [ names, images ] # move to the next 
```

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