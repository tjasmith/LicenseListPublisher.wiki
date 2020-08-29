# Validate license cross references

# Project abstract
## Project synopsis / Summary

### Background information
The SPDX license list is generated from a git repository of XML files. One of the fields maintained in the XML is the crossRef which is a URL cross reference for the license which may be valid or it may also be a "dead link". The LicenseListPublisher is the tool that generates the web pages and the output formats. The output formats can be found in the SPDX license list data git repository. Issue #60 for the LicenseListPublisher describes a request to include a validity attribute.

This project is two-fold:

This project is two fold:
### Firstly;
Check if a license url is valid. This should be seamless and using a timeout will be too slow, so, the best solution will be evaluated based on the performance.
### Secondly;
Compare the license text obtained from the url(if the url is valid) to the current license text and determine whether they match.


# What is the project about? Why is it important?
This project’s main focus is on establishing whether a given license url is valid, and checking its license text to determine whether it matches the current license text.
It is important because license urls could be annotated with their validity status, and having licenses that do not have a license text could be a problem and must be identified easily, to better provide the license text.

# Project description
The target repository is License list publisher, which is the source code repository for the tool that generates license data found in the license-list-data repository. The source for the the data is located in the license-list-XML repository.

# Requirements:

## Check for license link validity
This stackoverflow answer gives a concise solution to this issue, by making use of a stream and just checking the http head returned, to establish if the url is valid or not. Write java function to make use of the answer above to find link validity.

## If link is valid, check if license from url matches
### Parse the xml file of the license
### Read the xml file
### Validate the xml before parsing
### Examine elements: Parse

## Get the complete license text from the xml file. This will be got from parsing the xml.
## Get the license url(s)
## Use the url to execute (1) above. If the link is valid, as established by (1) above, get the content of the html by making another http request. This time, the content of the html will be gotten, not just the HEAD as in the previous request.
## Parse the html content to get the complete license text. I shall use jsoup for this.
## Compare the license text from the html to that from the xml file
## Observe the performance of the above tasks, and optimize
## Test the entire process manually, and write tests


# Pull requests made:
* https://github.com/spdx/tools/pull/252
* https://github.com/spdx/LicenseListPublisher/pull/71
* https://github.com/spdx/LicenseListPublisher/pull/70
* https://github.com/spdx/tools/pull/250
* https://github.com/spdx/tools/pull/249
* https://github.com/spdx/tools/pull/248
* https://github.com/spdx/LicenseListPublisher/pull/64
* https://github.com/spdx/tools/pull/239


# Work done:

* Discuss project requirements
* Establish work plan moving forward
* Do necessary research on tools that could be of help(jsoup)
* Propose display format with tech and legal teams
* Change design for more decoupling from the tools repo
* Use URLValidator to check url validity
* Remove whitespace in files in repo
* Write methods for the following checks:
- url validity
- url live status
- url is wayback url?
- timestamp
- url match?
* Change license match check for more convenience to the legal team
* Improve performance by use of multi-threading
* Optimize performance improvements to account for errors
* Write class for Crossrefs details(in case there are changes in the future) with string and json possible formats


Current status:
Url Match check



