# Downloading binary files
When downloading binary files, there is a specific requirement documented [here](https://github.com/request/request#requestoptions-callback) that if you expect to receive binary data from a response, you should specify `encoding: null` on the request object to ensure that the response is not treated as the default 'UTF-8'.

# Arrays-looping and iteration