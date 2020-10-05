**# Welcome to the getdata wiki!**
***


# Descrition
***
Retrieves data from webpage and use caching mechanism to retrieve data from cache if run more than once


# Usage
***
getData(url, ..., headers = NULL, cached = TRUE)


# Arguments
***
* 1. url - url of webpage to retrieve
* 1. headers - list/json format input for custom headers
* 1. cached - returns a updated result if cached = FALSE


# Examples
***
getData("www.cnn.com")
getData("http://echo.jsontest.com/fieldkey/fieldvalue/purpose/test",headers='{"Customheader":"CS"}')
getData("http://echo.jsontest.com/fieldkey/fieldvalue/purpose/test",headers=list(Customheader="CS"))
getData("www.cnn.com",cached=FALSE)