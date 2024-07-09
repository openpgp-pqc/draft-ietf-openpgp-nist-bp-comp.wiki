# Guide to the draft submission 

## Manual submission
This was used for version 00

* The draft needs to be submitted to https://datatracker.ietf.org/submit/
* An XML file is required for the submission. However, the toolchain in our version of the RFC template deletes the XML file after compilation for some reason. Thus we need to convert the .md to an XML file by using
the conversion service: https://author-tools.ietf.org/
* Then, in the XML file, the draft name appears twice at the very beginning in the document. It ends in the string "-latest". This must be changed to the actual next two-digit version number manually, e.g. "-01".
* Then it can be submitted to https://datatracker.ietf.org/submit/

## Submission through GitHub CI

* https://github.com/martinthomson/i-d-template/blob/main/doc/SUBMITTING.md#using-continuous-integration