# Hyperpotamus Documentation
## Intro
Hyperpotamus allows you to write simple, human-readable scripts that automate sending parameterized http requests and then validating or capturing data from the responses. The script syntax allows for a lot of short-cuts and simplifications, but can also be expanded to include much more detail. 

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